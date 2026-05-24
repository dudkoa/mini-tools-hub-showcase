# Agent API — Mortgage Calculator

## Overview

The Mini-Tools Mortgage Calculator exposes a RESTful API designed for LLM agents. An agent sends structured loan parameters; the API validates, enriches with current reference rates, and returns a permanent URL that opens a pre-filled interactive calculator.

**Base URL:** `https://minitools.by`

---

## Discovery

AI agents can discover this API through standard conventions:

| Method | URL                           | What It Returns                        |
| ------ | ----------------------------- | -------------------------------------- |
| GET    | `/.well-known/ai-plugin.json` | Plugin manifest (ChatGPT/agent format) |
| GET    | `/.well-known/openapi.json`   | Full OpenAPI 3.1 specification         |
| GET    | `/.well-known/mcp.json`       | MCP server discovery manifest          |
| GET    | `/openapi.json`               | Full OpenAPI 3.1 specification (alias) |

The HTML `<head>` also includes:

```html
<link
  rel="api"
  type="application/json"
  href="/.well-known/openapi.json"
  title="Mortgage Calculator Agent API (OpenAPI 3.1)"
/>
```

---

## Endpoint

```
POST /api/agent/mortgage
Content-Type: application/json
```

### What It Does

1. Validates the request body against a Zod schema
2. Injects reference rates from the server cache (when not provided)
3. Encodes all parameters into the internal URL state format (compressed, checksummed)
4. Returns a canonical permanent link

The endpoint is **stateless and idempotent** — no server-side persistence occurs.

---

## Parameters

### Required (4 fields)

| Field             | Type    | Constraint | Description                                          |
| ----------------- | ------- | ---------- | ---------------------------------------------------- |
| `propertyPrice`   | number  | > 0        | Sale price of the property                           |
| `downPayment`     | number  | >= 0       | Down payment amount (or percent if mode = "percent") |
| `termMonths`      | integer | > 0        | Loan term in months (e.g. 240 = 20 years)            |
| `interestRatePct` | number  | >= 0       | Annual nominal interest rate in percent              |

### Optional

| Field                 | Type                    | Default          | Description                      |
| --------------------- | ----------------------- | ---------------- | -------------------------------- |
| `propertyCurrency`    | `BYN` \| `USD` \| `EUR` | `BYN`            | Currency of the property price   |
| `downPaymentCurrency` | `BYN` \| `USD` \| `EUR` | same as property | Currency of the down payment     |
| `startDate`           | `YYYY-MM-DD`            | current month    | Loan start date (first of month) |
| `label`               | string (max 200)        | —                | Human-readable scenario name     |
| `reference`           | object                  | auto from cache  | NBRB rates (see below)           |
| `editing`             | object                  | defaults         | Advanced calculator preferences  |

### Reference Rates (auto-injected when omitted)

When you omit the `reference` object, the server automatically uses current NBRB rates from its internal cache (refreshed daily after midnight Minsk time). You can override individual values:

| Field                | Type          | Source | Description                             |
| -------------------- | ------------- | ------ | --------------------------------------- |
| `refinancingRatePct` | number (>= 0) | NBRB   | Central bank refinancing rate, % annual |
| `usdToByn`           | number (> 0)  | NBRB   | Official USD → BYN exchange rate        |
| `eurToByn`           | number (> 0)  | NBRB   | Official EUR → BYN exchange rate        |

### Advanced Editing Options

| Field                       | Type                          | Default   | Description                          |
| --------------------------- | ----------------------------- | --------- | ------------------------------------ |
| `editing.downPaymentMode`   | `amount` \| `percent`         | `amount`  | How to interpret downPayment         |
| `editing.repaymentMethod`   | `annuity` \| `differentiated` | `annuity` | Loan repayment method                |
| `editing.twoPeriodsEnabled` | boolean                       | `false`   | Two-period rate structure            |
| `editing.period1Mode`       | `manual` \| `formula`         | `manual`  | Period 1 rate determination          |
| `editing.period2`           | object                        | —         | Period 2 settings (see OpenAPI spec) |

---

## Request Examples

### Minimal (4 required fields)

```json
{
  "propertyPrice": 250000,
  "downPayment": 50000,
  "termMonths": 240,
  "interestRatePct": 9.5
}
```

Server auto-injects current NBRB rates. This is the simplest possible call.

### With Currency (USD property)

```json
{
  "propertyPrice": 85000,
  "downPayment": 17000,
  "termMonths": 180,
  "interestRatePct": 11.2,
  "propertyCurrency": "USD",
  "downPaymentCurrency": "USD",
  "startDate": "2025-06-01",
  "label": "Family apartment — agent scenario"
}
```

### With Explicit Reference Rates

```json
{
  "propertyPrice": 250000,
  "downPayment": 50000,
  "termMonths": 240,
  "interestRatePct": 9.5,
  "reference": {
    "refinancingRatePct": 9.5,
    "usdToByn": 3.27,
    "eurToByn": 3.56
  }
}
```

### Full (all options, two-period structure)

```json
{
  "propertyPrice": 300000,
  "downPayment": 60000,
  "termMonths": 300,
  "interestRatePct": 8.0,
  "propertyCurrency": "BYN",
  "downPaymentCurrency": "BYN",
  "startDate": "2025-09-01",
  "label": "Premium apartment — two periods",
  "reference": {
    "refinancingRatePct": 10.0,
    "usdToByn": 3.4,
    "eurToByn": 3.7
  },
  "editing": {
    "downPaymentMode": "amount",
    "repaymentMethod": "differentiated",
    "twoPeriodsEnabled": true,
    "period1Mode": "manual",
    "period2": {
      "period1LengthMonths": 60,
      "mode": "formula",
      "marginPct": 3.5
    }
  }
}
```

---

## Response

### 200 OK — URL Generated

```json
{
  "url": "https://minitools.by/mortgage?state=v.1.a1b2c3d4.eJy...",
  "params": {
    "propertyPrice": 250000,
    "downPayment": 50000,
    "termMonths": 240,
    "interestRatePct": 9.5,
    "propertyCurrency": "BYN",
    "downPaymentCurrency": "BYN",
    "repaymentMethod": "annuity"
  },
  "meta": {
    "version": 1,
    "permanent": true,
    "generatedAt": "2025-05-13T12:00:00.000Z"
  }
}
```

- `url` — Give this to the user. It opens the full interactive calculator with all parameters pre-filled.
- `params` — Echo of validated/normalized inputs.
- `meta.permanent` — Always `true`. The link never expires (state is encoded in the URL itself).

### 400 — Invalid JSON

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request body must be valid JSON.",
    "details": [{ "path": "body", "message": "Failed to parse JSON" }]
  }
}
```

### 422 — Validation Failed

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed. Check details for field-level errors.",
    "details": [
      { "path": "propertyPrice", "message": "Number must be greater than 0" },
      { "path": "termMonths", "message": "Expected integer, received float" }
    ]
  }
}
```

### 405 — Method Not Allowed

```json
{
  "error": {
    "code": "METHOD_NOT_ALLOWED",
    "message": "Use POST with a JSON body. See documentation for the request schema."
  }
}
```

---

## Using with LLM Agents

### Prompt for ChatGPT / Claude / Any Agent

Give this instruction to your LLM:

> You have access to the Mini-Tools Mortgage Calculator API.
>
> To calculate a mortgage, POST to `https://minitools.by/api/agent/mortgage` with JSON body containing at minimum: `propertyPrice`, `downPayment`, `termMonths`, `interestRatePct`.
>
> Reference rates (NBRB refinancing, FX) are auto-filled by the server. You don't need to look them up.
>
> Return the `url` from the response to the user — they click it to see the full interactive calculator.

### Example Conversation

**User:** "Calculate mortgage for 200k BYN apartment, 20% down, 15 years at 11%"

**Agent thinks:**

- propertyPrice = 200000
- downPayment = 200000 × 0.20 = 40000
- termMonths = 15 × 12 = 180
- interestRatePct = 11.0

**Agent calls:**

```json
POST https://minitools.by/api/agent/mortgage
{
  "propertyPrice": 200000,
  "downPayment": 40000,
  "termMonths": 180,
  "interestRatePct": 11.0
}
```

**Agent responds:** "Here's your mortgage calculation: [link]. You'll pay approximately X BYN monthly with annuity repayment over 15 years."

---

## Testing with curl

```bash
# Minimal call
curl -s -X POST https://minitools.by/api/agent/mortgage \
  -H "Content-Type: application/json" \
  -d '{"propertyPrice":250000,"downPayment":50000,"termMonths":240,"interestRatePct":9.5}' \

# Verify validation errors
curl -s -X POST https://minitools.by/api/agent/mortgage \
  -H "Content-Type: application/json" \
  -d '{"propertyPrice":-1,"downPayment":50000,"termMonths":240,"interestRatePct":9.5}' \

# Fetch the OpenAPI spec
curl -s https://minitools.by/.well-known/openapi.json | jq .info
```

---

## Rate Limiting

The endpoint is rate-limited at 5 requests/second per IP with a burst of 10. This is sufficient for any reasonable agent use case.

---

## Machine-Readable Spec

The full OpenAPI 3.1 specification is available at:

- **Runtime:** `GET https://minitools.by/.well-known/openapi.json` (or `/openapi.json`)
- **In this repo:** [`../openapi/openapi.json`](../openapi/openapi.json)

---

## MCP Server — Tool-Use Integration

Beyond the REST API, Mini-Tools provides a **Model Context Protocol (MCP) server** that wraps the API into executable tools. AI agents that support MCP (Claude, Kiro, Cursor, Windsurf) can load the server and use the tools directly — no prompt engineering or HTTP knowledge required.

### How It Works

```
AI Agent (Claude, Kiro, Cursor)
  │
  │  Loads: @minitools/mcp-server (stdio or SSE)
  │
  │  Tool call: build_mortgage_url({
  │    propertyPrice: 250000,
  │    downPayment: 50000,
  │    termMonths: 240,
  │    interestRatePct: 9.5
  │  })
  │
  └─► Returns: permanent calculator URL + summary
```

### Available Tools

| Tool | Description |
|------|-------------|
| `build_mortgage_url` | Build a pre-filled mortgage calculator URL (calls POST /api/agent/mortgage) |
| `get_reference_rates` | Get current NBRB rates — refinancing, USD→BYN, EUR→BYN (calls GET /api/agent/rates) |
| `validate_mortgage_params` | Validate parameters locally with Zod (no network call) |

### Setup (Claude Desktop)

```json
{
  "mcpServers": {
    "minitools-mortgage": {
      "command": "npx",
      "args": ["-y", "@minitools/mcp-server"],
      "env": {
        "MINITOOLS_API_TOKEN": "your-token-here"
      }
    }
  }
}
```

### Key Advantages Over Raw HTTP

| Aspect | REST API | MCP Server |
|--------|----------|------------|
| Agent setup | Prompt engineering + HTTP client | Load server config (3 lines of JSON) |
| Parameter validation | Agent must parse error responses | `validate_mortgage_params` gives pre-flight check |
| Reference rates | Agent must decide: provide or omit? | Clearly documented as "auto-injected" |
| Response format | Raw JSON to interpret | Pre-formatted text ready to relay to user |
| Discovery | Agent reads OpenAPI spec | Agent loads tools automatically |

### Transport Options

| Transport | Use Case | Connection |
|-----------|----------|------------|
| stdio | Desktop agents (Claude, Kiro, Cursor) | `npx @minitools/mcp-server` |
| SSE | Web-based agents, remote integrations | `GET https://minitools.by/mcp/sse` |

### MCP Discovery

The MCP manifest is available at `GET /.well-known/mcp.json` and includes:
- Server name and description
- Available transports (stdio command + SSE URL)
- List of tools with descriptions
- Required environment variables

### Reference Rates Endpoint

A lightweight endpoint added to support the MCP `get_reference_rates` tool:

```
GET /api/agent/rates
```

Returns:
```json
{
  "refinancingRatePct": 9.5,
  "usdToByn": 3.27,
  "eurToByn": 3.56,
  "updatedAt": "2025-05-21T00:01:23.456Z",
  "forDate": "2025-05-21",
  "stale": false
}
```

No authentication required. Cached with 5-minute TTL.

---

## Integration Layers Summary

```
┌────────────────────────────────────────────────────────────────┐
│                     DISCOVERY                                   │
├────────────────┬─────────────────┬─────────────────────────────┤
│ ai-plugin.json │  openapi.json   │  mcp.json                   │
│ (ChatGPT)      │  (Any HTTP bot) │  (MCP agents)               │
├────────────────┴─────────────────┴─────────────────────────────┤
│                     INTEGRATION                                 │
├────────────────┬─────────────────┬─────────────────────────────┤
│ ChatGPT plugin │  Direct HTTP    │  MCP tools (stdio/SSE)      │
│ (OpenAI)       │  (curl, fetch)  │  (Claude, Kiro, Cursor...)  │
├────────────────┴─────────────────┴─────────────────────────────┤
│                     TRANSPORT                                   │
├────────────────────────────────────────────────────────────────┤
│  POST /api/agent/mortgage    GET /api/agent/rates              │
│  (build URL)                 (reference rates)                 │
└────────────────────────────────────────────────────────────────┘
```
