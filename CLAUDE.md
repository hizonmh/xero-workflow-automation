# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Xero accounting API integration project. It contains reference skill files for building workflow automations and a configured MCP server for direct Xero API interaction.

## MCP Server

The Xero MCP server (`@xeroapi/xero-mcp-server`) is configured in `.mcp.json` and provides 65 tools for interacting with Xero (invoices, contacts, payments, bank transactions, credit notes, quotes, items, manual journals, tracking categories, reports, payroll). Credentials must be set in `.mcp.json` before use.

## Skill Files

Reference documentation lives in `skills/`:

| File | Purpose |
|------|---------|
| `xero-oauth2.md` | OAuth2 flows, scopes (broad + granular), token management |
| `xero-accounting-api.md` | All API endpoints, methods, filtering, pagination, bulk ops |
| `xero-webhooks.md` | Webhook events, HMAC-SHA256 verification, processing patterns |
| `xero-best-practices.md` | Rate limits, certification, error handling |
| `xero-workflow-patterns.md` | 8 automation patterns with architecture and code examples |
| `xero-mcp-tools.md` | All 65 MCP tools with usage patterns and workflow examples |
| `xero-prompt-library.md` | 16 integration blueprints, 8 architecture patterns |

Read the relevant skill file before implementing any Xero integration feature.

## Key Technical Constraints

- **API Base:** `https://api.xero.com/api.xro/2.0/`
- **Rate limits:** 60/min, 5,000/day per connection; 5 concurrent; 10,000/min app-wide
- **Bulk ops:** Up to 50 records per request, 3.5MB max
- **Token lifetime:** Access token = 30 min, Refresh token = 60 days unused
- **Scopes:** Apps created on/after March 2, 2026 must use granular scopes (broad scopes sunset September 2027)
- **Webhooks:** Must respond within 5 seconds; verify HMAC-SHA256 against raw body (not parsed JSON)
- **Dates:** Xero uses `/Date(milliseconds)/` format; send dates as ISO 8601
