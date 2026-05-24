# MCP Analytics Integration

## Overview

The Analytics Gateway is also available as a **Model Context Protocol (MCP) server** — `@minitools/mcp-analytics`. Any MCP-compatible AI agent (Claude, Kiro, Cursor, Windsurf) can load the server and immediately query telemetry data through structured tool calls, without composing raw HTTP requests.

This is the second MCP server in the Mini-Tools ecosystem:

| MCP Server | Package | Purpose |
|-----------|---------|---------|
| `@minitools/mcp-server` | Mortgage calculator | Build pre-filled calculator URLs |
| **`@minitools/mcp-analytics`** | **Analytics gateway** | **Query telemetry data** |

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│  AI Agent (Claude Desktop, Kiro, Cursor, etc.)          │
│  loads: @minitools/mcp-analytics                        │
│                                                         │
│  Available tools:                                       │
│   • get_analytics_schema     — table schema + rules     │
│   • query_analytics          — execute structured query │
│   • validate_analytics_query — local validation         │
└─────────────┬───────────────────────────────────────────┘
              │ MCP protocol (stdio or SSE)
              ▼
┌─────────────────────────────────────────────────────────┐
│  @minitools/mcp-analytics (Node.js / TypeScript)        │
│                                                         │
│  - Bearer token REQUIRED (ANALYTICS_AGENT_SECRET)       │
│  - Formats results as markdown tables                   │
│  - Local validation mirrors server-side rules           │
└─────────────┬───────────────────────────────────────────┘
              │ HTTPS + Bearer token
              ▼
┌─────────────────────────────────────────────────────────┐
│  https://minitools.by                                   │
│  GET  /api/analytics/schema   — handshake               │
│  POST /api/analytics/query    — execute query           │
│                                                         │
│  └─► Analytics Reader Sidecar → telemetry.db (SQLite)   │
└─────────────────────────────────────────────────────────┘
```

---

## Tools

### `get_analytics_schema`

Fetches the full schema from the server: table name, 14 column definitions with types, allowed operators, aggregates, functions, query rules, and example queries. Call once per session as a handshake.

**Parameters:** None.

### `query_analytics`

Executes a structured read-only query against the telemetry database.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `select` | `string[]` | Yes | Columns or aggregate expressions (max 20) |
| `filters` | `Filter[]` | No | WHERE conditions, AND-combined (max 20) |
| `groupBy` | `string[]` | No | GROUP BY columns (max 10) |
| `orderBy` | `OrderBy[]` | No | ORDER BY clauses (max 5) |
| `limit` | `number` | No | Row limit, 1–1000 (default: 100) |

**Filter structure:**
```json
{ "column": "server_ts", "operator": ">=", "value": 1747353600000 }
```

**OrderBy structure:**
```json
{ "column": "visitors", "direction": "DESC" }
```

**Returns:** Markdown-formatted table with results, row count, and truncation indicator.

### `validate_analytics_query`

Local-only validation — runs the same rules as the server without making a network call. Useful for agents to check query structure before executing.

**Parameters:** Same as `query_analytics`.

---

## Example Agent Session

```
User: "How many unique visitors today?"

Agent calls: get_analytics_schema (once, at session start)
Agent calls: query_analytics
  select: ["COUNT(DISTINCT session_id) AS unique_visitors"]
  filters: [{ "column": "server_ts", "operator": ">=", "value": 1747353600000 }]

Agent responds: "Today you've had 142 unique visitors across all tools."
```

```
User: "Break that down by country"

Agent calls: query_analytics
  select: ["country", "COUNT(DISTINCT session_id) AS visitors"]
  filters: [{ "column": "server_ts", "operator": ">=", "value": 1747353600000 },
            { "column": "country", "operator": "IS NOT NULL" }]
  groupBy: ["country"]
  orderBy: [{ "column": "visitors", "direction": "DESC" }]
  limit: 10

Agent presents: Markdown table with country breakdown
```

---

## Configuration

### Environment Variables

| Variable | Default | Required | Description |
|----------|---------|----------|-------------|
| `ANALYTICS_AGENT_SECRET` | — | **Yes** | Bearer token for API auth |
| `MINITOOLS_BASE_URL` | `https://minitools.by` | No | API base URL |
| `PORT` | `3200` | No | SSE server port |

### Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "minitools-analytics": {
      "command": "npx",
      "args": ["-y", "@minitools/mcp-analytics"],
      "env": {
        "ANALYTICS_AGENT_SECRET": "your-token"
      }
    }
  }
}
```

### Kiro (workspace MCP config)

```json
{
  "mcpServers": {
    "minitools-analytics": {
      "command": "npx",
      "args": ["-y", "@minitools/mcp-analytics"],
      "env": {
        "ANALYTICS_AGENT_SECRET": "your-token"
      }
    }
  }
}
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "minitools-analytics": {
      "command": "npx",
      "args": ["-y", "@minitools/mcp-analytics"],
      "env": {
        "ANALYTICS_AGENT_SECRET": "your-token"
      }
    }
  }
}
```

---

## Transport Modes

| Mode | Use Case | Command |
|------|----------|---------|
| **stdio** | Desktop agents (Claude, Kiro, Cursor) | `ANALYTICS_AGENT_SECRET=xxx node dist/index.js` |
| **SSE** | Web-based agents, remote integrations | `ANALYTICS_AGENT_SECRET=xxx PORT=3200 node dist/sse.js` |

---

## Security

The analytics MCP server enforces stricter security than the mortgage MCP server:

| Aspect | Mortgage MCP | Analytics MCP |
|--------|-------------|---------------|
| Token | Optional in dev mode | **Always required** (fail-fast) |
| Discovery | Listed in `.well-known/mcp.json` | **Not discoverable** (by design) |
| Data returned | A single URL | Tabular telemetry data |

Additional protections:
- All queries are SELECT-only on `telemetry_events`
- Column names and operators validated against allowlists
- All filter values are parameterized (no SQL injection)
- Results capped at 1000 rows
- No PII is stored in the telemetry database

The analytics MCP server is intentionally **not** listed in `/.well-known/mcp.json` or `ai-plugin.json`. It must be explicitly configured by the operator with a pre-shared token.

---

## Queryable Data

Agents can answer questions about:

- **Traffic:** unique visitors, pageviews, sessions by time period
- **Pages:** most visited pages, engagement per SPA
- **Geography:** country-level breakdown
- **Campaigns:** UTM source/medium/campaign effectiveness
- **Trends:** daily/weekly/monthly traffic patterns
- **Events:** specific user actions (share, save, calculate)

---

## Related Documentation

- [`analytics-agent-gateway.md`](analytics-agent-gateway.md) — REST API details for the Analytics Gateway
- [`agent-api.md`](agent-api.md) — Mortgage calculator agent API (REST + MCP)
- [`security-model.md`](security-model.md) — Defense-in-depth security across all endpoints
