# Architecture Overview

## System Architecture

```
                         ┌─────────────────────────────────┐
                         │           INTERNET               │
                         └────────────────┬────────────────┘
                                          │ :443 (TLS)
                         ┌────────────────▼────────────────┐
                         │      NGINX / OpenResty           │
                         │  - TLS termination (Let's Encrypt)│
                         │  - Static asset caching (1yr)    │
                         │  - Per-endpoint rate limiting    │
                         │  - GeoIP enrichment (optional)   │
                         └──┬────────────────┬─────────┬───┘
                            │ :3000          │ :3100   │ :3101
               ┌────────────▼──────────┐  ┌─▼──────┐  ┌─▼──────────┐
               │  TanStack Start App   │  │Writer  │  │Reader      │
               │  (Node.js / Nitro)    │  │Sidecar │  │Sidecar     │
               │                       │  │        │  │(read-only) │
               │  Routes:              │  │POST    │  │POST        │
               │  - /* (SSR + SPAs)    │  │/ingest │  │/query      │
               │  - /api/telemetry     │  │        │  │            │
               │  - /api/reference     │  └───┬────┘  └───┬────────┘
               │  - /api/agent/*       │      │            │
               │  - /api/analytics/*   │      ▼            ▼
               └───────────────────────┘  ┌────────────────────┐
                                          │  telemetry.db      │
                                          │  (SQLite, WAL)     │
                                          └────────────────────┘
```

---

## Application Structure

Mini-Tools Hub is a **monolithic TanStack Start application** hosting multiple independent SPAs. Key architectural decisions:

### One Router, Many SPAs

All SPAs share a single file-based router (TanStack Router). Each SPA:

- Lives in its own directory (`src/loan-builder/`, `src/hypothesizer/`)
- Has its own scoped CSS design tokens (activated by a `.spa-*` wrapper class)
- Loads its stylesheet only when the route is active (`?url` import → `<link>` tag)
- Can be rendered with or without SSR (per-route `ssr: false` flag)

### CSS Scope Isolation

Tailwind CSS v4 resolves utilities via CSS custom properties. Each SPA defines its own token values inside a `.spa-*` class:

```css
.spa-loan-builder {
  --background: oklch(0.98 0.01 220);
  --primary: oklch(0.55 0.15 220);
  /* ...40+ tokens... */
}
```

Shared components (BrandMark, LanguageSwitcher) use only CSS-variable-based utilities — they inherit the correct palette from whichever SPA renders them.

### Server-Side Capabilities

The app runs on Nitro (Node.js) providing:

- SSR for SEO-critical pages (home, hypothesizer)
- Client-only rendering for complex SPAs (mortgage calculator uses `ssr: false`)
- API routes for telemetry, reference data, and agent integration
- Server-side rate caching for NBRB rates (midnight expiry, thundering-herd prevention)

---

## Deployment

- **Server:** VPS with 1Panel + OpenResty (NGINX fork)
- **Process manager:** systemd (main app + telemetry writer + analytics reader)
- **TLS:** Let's Encrypt via 1Panel auto-renewal
- **Build:** Vite + Nitro → `.output/server/index.mjs`
- **Database:** SQLite in WAL mode (telemetry only, no user data on server)

### Services

| Service            | Port | Purpose                                     |
| ------------------ | ---- | ------------------------------------------- |
| TanStack Start App | 3000 | SSR, SPAs, all API routes                   |
| Telemetry Writer   | 3100 | INSERT events into SQLite (localhost only)  |
| Analytics Reader   | 3101 | SELECT queries from SQLite (localhost only) |

---

## Data Flow: Analytics

```
Browser SPA
  └─► spaTracker.track('event_name', { payload })
        └─► batched sendBeacon → POST /api/telemetry
              └─► App validates (origin check, schema, freshness)
                    └─► Forward to Writer Sidecar (localhost:3100)
                          └─► INSERT INTO telemetry.db
```

No IP addresses are stored. Sessions are anonymous UUIDs from `sessionStorage`. Geographic data comes from NGINX GeoIP headers (country code only).

---

## Data Flow: AI Agent Integration

```
LLM Agent
  │
  ├─── REST API path (any HTTP-capable agent):
  │    1. GET /.well-known/ai-plugin.json  (discover API)
  │    2. GET /.well-known/openapi.json    (read contract)
  │    3. POST /api/agent/mortgage          (build URL)
  │
  ├─── MCP path (Claude, Kiro, Cursor, Windsurf):
  │    1. Load @minitools/mcp-server (stdio or SSE)
  │    2. Call tool: build_mortgage_url({ ... })
  │    3. Receive formatted result with URL
  │
  └─► App validates → enriches with NBRB cache → encodes URL state → returns link
```

The MCP server is a lightweight wrapper around the REST API — it validates parameters locally, calls POST /api/agent/mortgage, and formats the response as agent-friendly text. An additional `GET /api/agent/rates` endpoint exposes the NBRB rate cache for agents that want to display current rates.

The generated URL is self-contained (all state is in the URL itself). No server-side storage is needed.

---

## CI/CD Pipeline

Builds run on **GitHub Actions** and push container images to GitHub Container Registry (GHCR). The VPS is too weak for Docker builds, so all heavy lifting is offloaded to Actions runners.

### Images Produced

| Image                                            | Source context       |
| ------------------------------------------------ | -------------------- |
| `ghcr.io/bypy/mini-tools:latest`                | Root `Dockerfile`    |
| `ghcr.io/bypy/mini-tools/telemetry-writer:latest` | `telemetry-writer/`  |
| `ghcr.io/bypy/mini-tools/telemetry-reader:latest` | `telemetry-reader/`  |

Each image is also tagged with the commit SHA for rollback traceability.

### Trigger Modes

| Trigger              | Behavior                                                                                          |
| -------------------- | ------------------------------------------------------------------------------------------------- |
| **Push to `main`**   | Automatic — `dorny/paths-filter` detects which source paths changed and builds only affected images |
| **Manual dispatch**  | Via GitHub Actions UI — operator selects which images to build via checkboxes (independent of file changes) |

### Path-Based Change Detection

On push events, the pipeline uses [`dorny/paths-filter`](https://github.com/dorny/paths-filter) to determine which images need rebuilding:

| Filter             | Paths watched                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------------ |
| `app`              | `src/**`, `public/**`, `package.json`, `package-lock.json`, `vite.config.ts`, `tsconfig.json`, `Dockerfile`, `.github/workflows/deploy.yml` |
| `telemetry-writer` | `telemetry-writer/**`, `.github/workflows/deploy.yml`                                                  |
| `telemetry-reader` | `telemetry-reader/**`, `.github/workflows/deploy.yml`                                                  |

If none of the watched paths changed, no images are built (pipeline completes in seconds).

### Build Features

- **Docker Buildx** with GitHub Actions cache (`type=gha`) — subsequent builds reuse layer cache
- **Concurrency group** (`build-images`) — prevents parallel builds from conflicting
- **Telegram notification** — on successful build, a bot message lists which images are ready to pull

### Deployment Model (Pull-Based)

```
GitHub Actions (build) → GHCR (store) → VPS (manual pull via 1Panel)
```

There is no automatic deployment to the VPS. The operator pulls new images manually through 1Panel's container management UI, allowing inspection before any production change takes effect.

---

## Key Design Decisions

| Decision                                       | Rationale                                                    |
| ---------------------------------------------- | ------------------------------------------------------------ |
| Monolithic multi-SPA (not micro-frontends)     | Shared tooling, single deploy, tiny bundle per SPA           |
| Self-hosted SQLite analytics (not GA4)         | Privacy compliance, LLM-queryable, no cookies                |
| URL state compression (not server persistence) | Links are permanent, no database dependency                  |
| IndexedDB for scenarios (not cloud sync)       | Works offline, zero auth complexity                          |
| OpenAPI autodiscovery                          | Any LLM agent can use the product without custom integration |
| CSS scope isolation (not CSS modules)          | Tailwind v4 variable resolution makes it trivial             |
| Nitro/VPS (not serverless)                     | SQLite, long-running Node.js, predictable costs              |
| CI builds on Actions, pull-based deploy        | VPS too weak for Docker builds; manual pull prevents accidental rollouts |
| Path-based selective builds + manual dispatch  | Fast CI on routine pushes; operator override for ad-hoc rebuilds         |
