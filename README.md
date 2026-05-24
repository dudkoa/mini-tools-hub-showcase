# Mini-Tools Hub — Showcase

> A production-deployed multi-SPA platform built with AI coding assistants.  
> This repository contains **no source code** — only architectural documentation, API specifications, and examples of agent integration.

**Live app:** [https://minitools.by](https://minitools.by)  
**Mortgage Calculator:** [https://minitools.by/mortgage](https://minitools.by/mortgage)

---

## What Is This?

Mini-Tools Hub is a monolithic [TanStack Start](https://tanstack.com/start) application hosting multiple independent SPAs under a single domain. Currently live:

| Tool                | URL                                                   | What It Does                                                                                                                                  |
| ------------------- | ----------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Mortgage Calculator | [`/mortgage`](https://minitools.by/mortgage)         | Belarus-specific loan calculator: annuity & differentiated payments, multi-currency (BYN/USD/EUR), two-period rate structures, shareable URLs |
| Hypothesizer        | [`/hypothesizer`](https://minitools.by/hypothesizer) | Product hypothesis builder using Geoffrey Moore's template                                                                                    |
| Home                | [`/`](https://minitools.by)                          | Tool catalog with i18n (Russian, English, Belarusian)                                                                                         |

---

## Tech Stack

| Layer       | Technology                                                      |
| ----------- | --------------------------------------------------------------- |
| Framework   | TanStack Start + TanStack Router (file-based routing, SSR)      |
| UI          | React 19, Tailwind CSS v4, Radix UI / shadcn/ui                 |
| Validation  | Zod (every boundary: API, persistence, URL state)               |
| Persistence | IndexedDB (Dexie) + localStorage with versioned envelopes       |
| URL State   | fflate (deflate compression) + CRC32 + base64url                |
| Server      | Nitro (Node.js) on VPS                                          |
| Analytics   | Self-hosted SQLite pipeline (no third-party trackers)           |
| Agent API   | OpenAPI 3.1 with autodiscovery via `.well-known/ai-plugin.json` |
| MCP Servers | `@minitools/mcp-server` (mortgage) + `@minitools/mcp-analytics` (telemetry) |
| CI/CD       | GitHub Actions → GHCR (path-filtered builds + manual dispatch)  |
| Testing     | Vitest + happy-dom + fake-indexeddb (47 test files)             |

---

## Architecture Highlights

### CSS Scope Isolation

Each SPA has its own design tokens via a `.spa-*` wrapper class. Tailwind v4 CSS variables resolve contextually — SPAs never conflict with each other. Dark mode works per-SPA with three priority layers.

### Domain Engine (Mortgage Calculator)

Pure functions with **11 documented invariants** — the calculation engine has zero side effects, zero I/O. Supports:

- Annuity and differentiated repayment methods
- Multi-currency with FX conversion at scenario-bound rates
- One or two-period rate structures (manual rate or refinancing + margin)
- A formal zero-credit branch as a first-class result type

### Persistence & URL State

- IndexedDB stores scenario drafts and saved records via versioned envelopes
- URL state: `?state=v.<version>.<crc32>.<base64url(deflate(json))>` — compressed, checksummed, with partial recovery from damage
- 4-source hydration priority: URL → draft → saved/last-opened → new

### Self-Hosted Analytics

Custom telemetry pipeline: browser `sendBeacon()` → batched events → SQLite sidecar. No IP addresses stored. Privacy-compliant by design. Plus an LLM query gateway so product managers can ask questions in natural language.

The analytics data is also accessible via a dedicated **MCP server** (`@minitools/mcp-analytics`) — AI agents loaded in Claude, Kiro, or Cursor can query traffic, geography, UTM campaigns, and events through structured tool calls without writing SQL.

### CI/CD Pipeline

Docker images are built on GitHub Actions (the VPS is too weak for builds) and pushed to GitHub Container Registry. Two trigger modes:

- **Automatic (push to `main`):** `dorny/paths-filter` detects which source directories changed and builds only the affected images — the app, telemetry-writer, or telemetry-reader.
- **Manual dispatch:** Operator clicks "Run workflow" in the GitHub Actions UI and selects which images to rebuild via checkboxes — useful for config-only changes, cache busting, or ad-hoc rebuilds.

Deployment is pull-based: the operator manually pulls new images on the VPS through 1Panel, ensuring no accidental rollouts.

---

## AI Agent Integration

The mortgage calculator is **agent-ready** — any LLM can discover and call it. The analytics gateway adds a second integration point for querying telemetry data.

### Two Integration Paths

| Integration | Protocol | Discovery | Auth |
|-------------|----------|-----------|------|
| Mortgage Calculator | REST (OpenAPI) + MCP | Autodiscoverable via `.well-known` | Optional |
| Analytics Gateway | REST + MCP | **Not discoverable** (explicit config) | **Always required** |

### Discovery Chain

```
GET /.well-known/ai-plugin.json       → Plugin manifest
GET /openapi.json                      → Full OpenAPI 3.1 spec
POST /api/agent/mortgage               → Build a pre-filled calculator URL
```

### How It Works

1. Agent fetches the OpenAPI spec — learns parameters, types, examples
2. Agent asks the user for loan details (or extracts from context)
3. Agent POSTs to `/api/agent/mortgage` with structured JSON
4. API returns a permanent URL that opens the calculator with all fields pre-filled

### Minimal Request

```json
POST /api/agent/mortgage
Content-Type: application/json

{
  "propertyPrice": 250000,
  "downPayment": 50000,
  "termMonths": 240,
  "interestRatePct": 9.5
}
```

Reference rates (NBRB refinancing rate, USD/BYN, EUR/BYN) are **auto-injected from the server cache** when omitted.

### Response

```json
{
  "url": "https://minitools.by/mortgage?state=v.1.a1b2c3d4.eJy...",
  "params": {
    "propertyPrice": 250000,
    "downPayment": 50000,
    "termMonths": 240,
    "interestRatePct": 9.5,
    "propertyCurrency": "BYN",
    "repaymentMethod": "annuity"
  },
  "meta": {
    "version": 1,
    "permanent": true,
    "generatedAt": "2025-05-13T12:00:00.000Z"
  }
}
```

The user clicks the URL and sees a fully interactive calculator with their parameters.

---

## Try It Yourself

### Option 1: Open the Calculator

Go to [https://minitools.by/mortgage](https://minitools.by/mortgage) — enter any loan parameters and see the schedule update live. Share the URL with anyone.

### Option 2: Call the API from Your LLM

Give this prompt to ChatGPT, Claude, or any agent with HTTP tool access:

> "I want to calculate a mortgage for a 200,000 BYN apartment with 40,000 down payment, 20-year term at 10% annual rate. Call the Mini-Tools API at https://minitools.by/api/agent/mortgage with these parameters as JSON (POST, Content-Type: application/json) and give me the resulting URL."

The agent will return a clickable link to the pre-filled calculator.

### Option 3: Use curl

```bash
curl -s -X POST https://minitools.by/api/agent/mortgage \
  -H "Content-Type: application/json" \
  -d '{
    "propertyPrice": 200000,
    "downPayment": 40000,
    "termMonths": 240,
    "interestRatePct": 10.0
  }' | jq .url
```

---

## Repository Structure

```
mini-tools-hub-showcase/
├── README.md                          ← You are here
├── docs/
│   ├── architecture-overview.md       ← System architecture, CI/CD & deployment
│   ├── agent-api.md                   ← Full agent API documentation + examples
│   ├── analytics-agent-gateway.md     ← LLM query gateway for telemetry data
│   ├── mcp-analytics-integration.md   ← MCP server for analytics (tool-based access)
│   ├── domain-engine.md               ← Calculation engine invariants & design
│   └── security-model.md              ← Defense-in-depth across all endpoints
├── openapi/
│   └── openapi.json                   ← OpenAPI 3.1 specification (machine-readable)
└── LICENSE
```

---

## Insights from AI-Assisted Development

This project was built almost entirely with AI coding assistants. Key takeaways:

1. **Architecture is still human work.** AI writes implementations fast, but the structural decisions — how state flows, what invariants hold, where boundaries live — require human judgment.

2. **Explicit invariants are force multipliers.** Documenting 11 domain rules meant the AI could generate correct code on the first attempt for new features touching the engine.

3. **AI-native APIs are trivial to add.** OpenAPI spec + `.well-known` discovery took 2 hours. The return: any LLM can now use the product without custom integration.

4. **Self-hosted analytics + LLM gateway = accessible data.** Product managers query telemetry in natural language. No Grafana training needed.

5. **AI-assisted ≠ AI-generated.** Every decision in this codebase was made by a human. The AI accelerated implementation; it didn't replace engineering.

---

## Complexity Assessment

An independent assessment rated this project **6.5 / 10** on a complexity scale where:

- 1 = TODO list app
- 5 = Standard business application
- 8-9 = Full SaaS with auth, payments, real-time features
- 10 = Exchange-level infrastructure (Bybit, Binance)

What pushes it above average: domain engine with formal invariants, multi-layer persistence with migrations, URL state protocol, defense-in-depth security model, AI agent integration, custom analytics pipeline.

---

## License

Documentation in this repository is provided for educational and showcase purposes.  
The source code of Mini-Tools Hub is proprietary.

---

## Contact

Built by **Alexei Dudko** — aspiring AI Product Engineer.

[LinkedIn](https://www.linkedin.com/in/dudkoa/) · [minitools.by](https://minitools.by)
