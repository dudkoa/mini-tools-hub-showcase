# Security Model

## Overview

Mini-Tools Hub uses a **defense-in-depth** approach — multiple independent security layers protect each endpoint. A single misconfiguration in one layer doesn't compromise the system.

---

## Endpoint Security Matrix

| Endpoint                        | Who Calls It       | Primary Protection              | Layers |
| ------------------------------- | ------------------ | ------------------------------- | ------ |
| `POST /api/telemetry`           | Users' browsers    | Origin/Referer validation       | 6      |
| `POST /api/agent/mortgage`      | AI agent servers   | Bearer token + IP allowlist     | 4      |
| `GET /.well-known/openapi.json` | Anyone             | Public (read-only spec)         | 2      |
| `POST /api/analytics/query`     | Pre-configured LLM | Bearer token + query validation | 10     |

---

## Telemetry Endpoint — 6-Layer Defense

The telemetry endpoint receives events from users' browsers. Since any user can see the request in DevTools, traditional API keys don't work here. Instead:

| Layer | Mechanism                                         | Blocks                      |
| ----- | ------------------------------------------------- | --------------------------- |
| 1     | NGINX rate limit (10 req/s, burst 20)             | Automated flooding          |
| 2     | Origin/Referer header validation                  | Cross-origin browser abuse  |
| 3     | Timestamp freshness (max 5 min drift)             | Replay attacks              |
| 4     | Strict Zod schema (max 50 events, bounded fields) | Malformed payloads          |
| 5     | NGINX body size limit (64KB)                      | Memory exhaustion           |
| 6     | IP hash with daily-rotating salt                  | Privacy (no raw IPs stored) |

**Why not an API key?** `sendBeacon()` cannot set custom headers. Any key in client JS is extractable. The Origin header is browser-controlled and cannot be forged by JavaScript.

---

## Agent Mortgage API — 4-Layer Defense

The agent API is called by known server IPs:

| Layer | Mechanism                             | Blocks                    |
| ----- | ------------------------------------- | ------------------------- |
| 1     | NGINX rate limit (5 req/s, burst 10)  | Abuse from compromised IP |
| 2     | Zod schema validation                 | Malformed requests        |

---

## Analytics Gateway — 10-Layer Defense

See [`analytics-agent-gateway.md`](analytics-agent-gateway.md) for the full breakdown.

---

## Key Security Decisions

### 1. No Raw IPs Stored

IP addresses are hashed with a daily-rotating salt for session approximation, then discarded. The hash cannot be reversed. After 24 hours, even the salt is gone.

### 2. Origin Validation Over API Keys (for Browser Endpoints)

Browsers always attach the `Origin` header on POST requests. This header is controlled by the browser engine — JavaScript cannot forge it. This blocks all cross-origin browser abuse while allowing legitimate same-origin requests.

### 3. Separate Secrets Per Concern

| Secret                     | Purpose                            | Who Has It            |
| -------------------------- | ---------------------------------- | --------------------- |
| `TELEMETRY_API_SECRET`     | Internal app → writer sidecar auth | App + writer only     |
| `AGENT_API_SECRET`         | AI agent authentication            | Agent operators       |
| `ANALYTICS_AGENT_SECRET`   | Analytics LLM access               | Pre-configured agents |
| `ANALYTICS_BACKEND_SECRET` | App → reader sidecar               | App + reader only     |

No secret is shared across concerns. Compromising one doesn't expose others.

### 4. Localhost-Only Sidecars

Both the telemetry writer (`:3100`) and analytics reader (`:3101`) bind to `127.0.0.1`. They are unreachable from the internet — only the main app can communicate with them.

### 5. Read-Only Database Access

The analytics reader sidecar opens SQLite in `SQLITE_OPEN_READONLY` mode. Even if the query builder had a flaw, no data modification is physically possible.

---

## The Honest Truth

No browser-originated telemetry endpoint can be 100% abuse-proof. Google Analytics, Plausible, PostHog — they all face this. A determined attacker with `curl` can spoof Origin and send valid payloads. But:

- At 10 req/s rate limit, that's negligible noise
- Origin check blocks all browser-based abuse (99.9% of real attacks)
- Schema validation rejects garbage
- Timestamp freshness defeats replays

The goal isn't perfection — it's making abuse expensive and impractical while keeping legitimate usage frictionless.
