# Analytics Agent Gateway

## Purpose

Product managers and marketers want answers to questions like _"How many unique visitors this week?"_ or _"Which UTM campaign drives the most traffic?"_ — without learning SQL, Grafana, or any technical tool.

The Analytics Agent Gateway is a secure, read-only API that LLM agents query on their behalf.

---

## How It Works

```
User (natural language question)
  └─► LLM Agent (ChatGPT, Claude, custom bot)
        │
        │  Step 1: GET /api/analytics/schema   — learn table structure + query rules
        │  Step 2: POST /api/analytics/query   — structured query → tabular result
        │
        ├─► Authorization: Bearer <token>
        │
        └─► Mini-Tools App → Analytics Reader Sidecar → telemetry.db (read-only)
```

---

## Endpoints

| Method | Path                     | Purpose                                |
| ------ | ------------------------ | -------------------------------------- |
| GET    | `/api/analytics/schema`  | Table schema + query rules (handshake) |
| POST   | `/api/analytics/query`   | Execute structured read-only query     |
| GET    | `/api/analytics/openapi` | OpenAPI 3.1 spec (auth required)       |

All endpoints require `Authorization: Bearer <token>`.

---

## Example Interaction

**User asks:** "How many unique visitors today?"

**Agent builds query:**

```json
{
  "select": ["COUNT(DISTINCT session_id) AS unique_visitors"],
  "filters": [{ "column": "server_ts", "operator": ">=", "value": 1747353600000 }]
}
```

**API returns:**

```json
{
  "columns": ["unique_visitors"],
  "rows": [[142]],
  "rowCount": 1,
  "truncated": false
}
```

**Agent responds to user:** "Today you've had **142 unique visitors** across all tools."

---

## Query Capabilities

The agent can query:

- **Traffic:** unique visitors, pageviews, sessions by time period
- **Pages:** most visited pages, engagement per SPA
- **Geography:** country breakdown of users
- **Campaigns:** UTM source/medium/campaign effectiveness
- **Trends:** daily/weekly/monthly traffic patterns
- **Events:** specific user actions (share, save, calculate)

---

## Security Model (10 Layers)

| #   | Layer                             | Protects Against                |
| --- | --------------------------------- | ------------------------------- |
| 1   | Bearer token                      | Unauthorized access             |
| 2   | Expression allowlist (regex)      | SQL injection via SELECT        |
| 3   | Column name allowlist             | Access to non-existent columns  |
| 4   | Operator allowlist                | Dangerous SQL operations        |
| 5   | Parameterized values (`?`)        | SQL injection via filter values |
| 6   | SELECT-only enforcement           | Data modification               |
| 7   | Single table (`telemetry_events`) | Cross-table access              |
| 8   | Row limit (1000 max)              | Resource exhaustion             |
| 9   | NGINX rate limiting               | Brute force / flooding          |
| 10  | Internal sidecar secret           | Direct backend access           |

---

## Not Autodiscoverable (by Design)

Unlike the mortgage agent API (discoverable via `.well-known/ai-plugin.json`), the analytics gateway is **intentionally hidden**:

- Not in `robots.txt`
- Not in `.well-known/ai-plugin.json`
- Not in HTML `<link>` tags
- The agent must be pre-configured with the URL and token

This is a deliberate security choice — analytics data requires explicit access grants.

---

## Privacy

- **No IP addresses** are stored (hashed with daily-rotating salt, then discarded)
- Sessions are anonymous UUIDs from `sessionStorage`
- No email, name, or device fingerprint data exists
- Geographic data is country-level only (from NGINX GeoIP headers)
- The agent cannot identify individual users — only aggregate patterns
