# Xero Workflow Automation

Reference documentation and MCP server configuration for building workflow automations against the Xero accounting API.

## What's in here

- **`.mcp.json`** — Configuration for the `@xeroapi/xero-mcp-server` MCP server, which exposes 65 Xero tools (invoices, contacts, payments, bank transactions, credit notes, quotes, items, manual journals, tracking categories, reports, payroll) to a Claude Code session.
- **`CLAUDE.md`** — Project guidance loaded automatically by Claude Code.
- **`skills/`** — Topic-focused reference docs (see table below).

## Skill files

| File | Purpose |
|------|---------|
| [skills/xero-oauth2.md](skills/xero-oauth2.md) | OAuth2 flows, scopes (broad + granular), token management |
| [skills/xero-accounting-api.md](skills/xero-accounting-api.md) | API endpoints, methods, filtering, pagination, bulk ops |
| [skills/xero-webhooks.md](skills/xero-webhooks.md) | Webhook events, HMAC-SHA256 verification, processing patterns |
| [skills/xero-best-practices.md](skills/xero-best-practices.md) | Rate limits, certification, error handling |
| [skills/xero-workflow-patterns.md](skills/xero-workflow-patterns.md) | 8 automation patterns with architecture and code examples |
| [skills/xero-mcp-tools.md](skills/xero-mcp-tools.md) | All 65 MCP tools with usage patterns and workflow examples |
| [skills/xero-prompt-library.md](skills/xero-prompt-library.md) | 16 integration blueprints, 8 architecture patterns |

## Setting up the MCP server

1. Create a Xero app at https://developer.xero.com and obtain a **Client ID** and **Client Secret** (Custom Connection or standard OAuth app).
2. Replace the placeholders in [.mcp.json](.mcp.json):

   ```json
   "env": {
     "XERO_CLIENT_ID": "your-client-id",
     "XERO_CLIENT_SECRET": "your-client-secret"
   }
   ```

3. Restart Claude Code. The `xero` MCP server will run via `npx @xeroapi/xero-mcp-server@latest`.

> Alternatively, set `XERO_BEARER_TOKEN` to use a short-lived access token instead of a Custom Connection.

## Key technical constraints

- **API base:** `https://api.xero.com/api.xro/2.0/`
- **Rate limits:** 60/min and 5,000/day per connection; 5 concurrent; 10,000/min app-wide
- **Bulk ops:** Up to 50 records per request, 3.5 MB max
- **Token lifetime:** Access token 30 min, refresh token 60 days unused
- **Scopes:** Apps created on/after 2 March 2026 must use granular scopes; broad scopes sunset September 2027
- **Webhooks:** Must respond within 5 seconds; verify HMAC-SHA256 against the raw request body
- **Dates:** Xero returns `/Date(milliseconds)/`; send ISO 8601

## Usage

Read the relevant skill file before implementing a Xero integration feature. The MCP tools cover the most common read/write operations directly; the skill docs cover everything else (OAuth, webhooks, rate-limit handling, certification, end-to-end workflow patterns).
