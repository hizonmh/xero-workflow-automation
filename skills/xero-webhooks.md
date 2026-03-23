# Xero Webhooks

## Overview
Xero webhooks provide real-time push notifications when accounting data changes. They eliminate the need for constant polling and keep integrations in sync.

## Supported Event Categories

| Category | Events | Description |
|----------|--------|-------------|
| `CONTACT` | CREATE, UPDATE | Contact created or modified |
| `INVOICE` | CREATE, UPDATE | Invoice created or modified (includes archiving) |
| `CREDITNOTE` | CREATE, UPDATE | Credit note created or modified |
| `SUBSCRIPTION` | CREATE, UPDATE | App subscription changes |

## Webhook Payload Structure

```json
{
  "events": [
    {
      "resourceUrl": "https://api.xero.com/api.xro/2.0/Invoices/guid",
      "resourceId": "a]uuid",
      "eventDateUtc": "2024-01-15T10:30:00.000Z",
      "eventType": "UPDATE",
      "eventCategory": "INVOICE",
      "tenantId": "uuid",
      "tenantType": "ORGANISATION"
    }
  ],
  "firstEventSequence": 1,
  "lastEventSequence": 3,
  "entropy": "random-string"
}
```

### Payload Properties

| Field | Type | Description |
|-------|------|-------------|
| `events` | Array | Array of event objects |
| `events[].resourceUrl` | URI | URL to fetch the changed resource |
| `events[].resourceId` | UUID | ID of the changed resource |
| `events[].eventDateUtc` | DateTime | When the event occurred (UTC) |
| `events[].eventType` | String | `CREATE` or `UPDATE` |
| `events[].eventCategory` | String | `CONTACT`, `INVOICE`, `CREDITNOTE`, or `SUBSCRIPTION` |
| `events[].tenantId` | UUID | Organisation or application ID |
| `events[].tenantType` | String | `ORGANISATION` or `APPLICATION` |
| `firstEventSequence` | Integer | Sequence number of first event in batch |
| `lastEventSequence` | Integer | Sequence number of last event in batch |
| `entropy` | String | Random string for security validation |

### Credit Note Extra Fields
Credit note events include additional data:
- **Type:** `ACCPAYCREDIT` (supplier) or `ACCRECCREDIT` (customer)
- **Status:** `DRAFT`, `SUBMITTED`, `DELETED`, `AUTHORISED`, `PAID`, or `VOIDED`

## Signature Verification (HMAC-SHA256)

Every webhook request includes an `x-xero-signature` header. You **must** verify this signature.

### Algorithm
1. Get the raw request body (unparsed bytes)
2. Compute HMAC-SHA256 using your webhook signing key
3. Base64 encode the result
4. Compare with the `x-xero-signature` header value

### Node.js Example
```javascript
const crypto = require('crypto');

function verifyWebhookSignature(rawBody, signature, webhookKey) {
  const hash = crypto
    .createHmac('sha256', webhookKey)
    .update(rawBody)
    .digest('base64');
  return hash === signature;
}

// Express middleware — MUST use raw body parser
app.use('/webhooks/xero', express.raw({ type: 'application/json' }));

app.post('/webhooks/xero', (req, res) => {
  const signature = req.headers['x-xero-signature'];

  if (!verifyWebhookSignature(req.body, signature, WEBHOOK_KEY)) {
    return res.status(401).send();
  }

  // Signature valid — process events
  const payload = JSON.parse(req.body);
  // Queue events for async processing
  res.status(200).send();
});
```

### Python Example
```python
import hmac
import hashlib
import base64

def verify_webhook_signature(raw_body: bytes, signature: str, webhook_key: str) -> bool:
    computed = base64.b64encode(
        hmac.new(
            webhook_key.encode('utf-8'),
            raw_body,
            hashlib.sha256
        ).digest()
    ).decode('utf-8')
    return hmac.compare_digest(computed, signature)
```

## Critical Implementation Rules

### 1. Response Time
- Your endpoint **must respond within 5 seconds**
- Return `200 OK` if signature is valid
- Return `401 Unauthorized` if signature is invalid
- Do NOT process events synchronously — queue them for background processing

### 2. Raw Body Requirement
- **Frameworks that auto-parse JSON will break signature validation**
- You must access the raw, unparsed request body for HMAC calculation
- In Express: use `express.raw()` middleware, not `express.json()`
- In Flask: use `request.get_data()` not `request.json`
- In Django: use `request.body` not `request.POST`

### 3. Intent to Receive Validation
When you first register a webhook, Xero sends a validation payload:
- Respond with `200` for correctly signed payloads
- Respond with `401` for incorrectly signed payloads
- Xero sends **both** correct and incorrect payloads to verify your implementation
- You must handle both correctly to pass validation

### 4. Event Batching
- A single payload can contain events for **multiple tenants**
- Events can span **multiple categories** (contacts + invoices)
- Events can span **multiple event types** (create + update)
- Process each event independently

### 5. Idempotency
- You may receive the same event more than once
- Use `resourceId` + `eventDateUtc` + `eventType` as a deduplication key
- Design event handlers to be idempotent

## Setup Steps

1. **Register your app** in the Xero Developer Portal
2. **Create a webhook subscription** — select event categories (Invoices, Contacts, etc.)
3. **Configure your HTTPS endpoint** — must be publicly accessible
4. **Copy the webhook signing key** from the developer portal
5. **Pass Intent to Receive validation** — Xero tests your endpoint with valid and invalid signatures
6. **Start receiving events**

## Webhook URL Requirements
- Must be HTTPS (TLS)
- Must be publicly accessible
- Must respond within 5 seconds
- For development: use ngrok, Cloudflare Tunnel, or similar

## Retry Behavior
- If your endpoint fails to respond with `200`, Xero will retry
- Retries follow an exponential backoff pattern
- After repeated failures, the webhook subscription may be disabled
- Monitor webhook delivery health in the Xero Developer Portal

## Processing Pattern

```
Webhook received
  → Verify signature (sync, < 5 seconds)
  → Return 200 immediately
  → Queue event for background processing
  → Background worker:
    → Deduplicate event
    → Fetch full resource from Xero API using resourceUrl
    → Apply business logic
    → Update local state
```

## Common Pitfalls
1. **JSON parsing before verification** — breaks HMAC. Always verify against raw bytes.
2. **Synchronous processing** — causes timeouts. Queue and process async.
3. **Ignoring tenantId** — a single webhook can serve multiple organisations.
4. **Not handling duplicates** — events can be delivered more than once.
5. **Hardcoding event categories** — new categories may be added; handle unknown categories gracefully.
