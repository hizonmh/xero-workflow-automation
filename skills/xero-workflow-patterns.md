# Xero Workflow Automation Patterns

## Architecture Overview

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Xero API    │────▶│  Your App    │────▶│  Actions     │
│  Webhooks    │     │  (Processor) │     │  (Workflows) │
└──────────────┘     └──────────────┘     └──────────────┘
       │                     │                     │
       │              ┌──────┴──────┐              │
       │              │ Token Store │              │
       │              │ Event Queue │              │
       │              │ State Store │              │
       │              └─────────────┘              │
       │                                           │
       └── Poll (fallback) ◀───────────────────────┘
```

## Common Workflow Automations

### 1. Invoice Processing Pipeline

**Trigger:** New invoice created (webhook: `INVOICE.CREATE`)

```
Invoice Created
  → Fetch full invoice from API
  → Validate line items & tax codes
  → Match contact to internal CRM
  → Apply approval rules:
    - Amount < $500 → Auto-approve
    - Amount $500-$5000 → Manager approval
    - Amount > $5000 → Director approval
  → Update invoice status in Xero (AUTHORISED)
  → Send notification to approver
  → Log audit trail
```

**Scopes needed:** `accounting.invoices`, `accounting.contacts.read`, `offline_access`

### 2. Payment Reconciliation

**Trigger:** Scheduled (cron) or payment webhook

```
Fetch recent payments from Xero
  → Match payments to invoices
  → Update local payment records
  → Flag unmatched payments for review
  → Generate reconciliation report
  → Notify finance team of discrepancies
```

**Scopes needed:** `accounting.payments.read`, `accounting.invoices.read`, `accounting.banktransactions.read`, `offline_access`

### 3. Contact Sync (Bi-directional)

**Trigger:** Webhook (`CONTACT.CREATE`, `CONTACT.UPDATE`) + external CRM changes

```
Xero Contact Changed:
  → Fetch updated contact
  → Map fields to CRM schema
  → Check for conflicts (last-write-wins or manual merge)
  → Update CRM record
  → Log sync event

CRM Contact Changed:
  → Map fields to Xero schema
  → POST to Xero Contacts endpoint
  → Store Xero ContactID mapping
  → Log sync event
```

**Scopes needed:** `accounting.contacts`, `offline_access`

### 4. Overdue Invoice Reminders

**Trigger:** Daily scheduled task

```
Fetch AUTHORISED invoices where DueDate < today
  → Group by contact
  → Check reminder history (avoid over-sending)
  → For each overdue invoice:
    - 1-7 days overdue → Friendly reminder
    - 8-14 days overdue → Firm reminder
    - 15-30 days overdue → Final notice
    - 30+ days overdue → Escalate to collections
  → Send reminder via email/SMS
  → Add history note to Xero invoice
  → Log reminder sent
```

**Scopes needed:** `accounting.invoices.read`, `accounting.contacts.read`, `offline_access`

### 5. Automated Invoice Creation

**Trigger:** External event (e.g., project milestone, time tracking, order completion)

```
External event received
  → Look up Xero contact (create if missing)
  → Build invoice line items from external data
  → Set appropriate tax codes and account codes
  → POST invoice to Xero as DRAFT or AUTHORISED
  → Attach supporting documents (if any)
  → Send invoice via Xero email (optional)
  → Store invoice reference in external system
```

**Scopes needed:** `accounting.invoices`, `accounting.contacts`, `accounting.attachments`, `offline_access`

### 6. Financial Reporting Dashboard

**Trigger:** Scheduled (daily/weekly) or on-demand

```
Fetch reports from Xero:
  → Profit and Loss (current period vs. previous)
  → Balance Sheet (current snapshot)
  → Aged Receivables (outstanding debts)
  → Aged Payables (amounts owed)
  → Bank Summary (cash position)
  → Executive Summary (KPIs)
Transform data for dashboard display
  → Calculate trends and variances
  → Generate alerts for anomalies
  → Cache results to reduce API calls
```

**Scopes needed:** `accounting.reports.profitandloss.read`, `accounting.reports.balancesheets.read`, `accounting.reports.aged.read`, `accounting.reports.banksummary.read`, `accounting.reports.executivesummary.read`, `offline_access`

### 7. Expense Approval Workflow

**Trigger:** Expense claim submitted (poll or manual trigger)

```
New expense claim detected
  → Validate receipt attachments
  → Check against expense policy:
    - Category limits
    - Required approvals
    - Duplicate detection
  → Route for approval
  → On approval: Update status in Xero
  → On rejection: Notify submitter with reason
  → Generate expense report
```

**Scopes needed:** `accounting.classicexpenses`, `accounting.attachments.read`, `offline_access`

### 8. Credit Note Auto-Processing

**Trigger:** Webhook (`CREDITNOTE.CREATE`)

```
Credit note created
  → Fetch full credit note details
  → Validate against original invoice
  → Auto-allocate to matching invoice (if policy allows)
  → Notify relevant stakeholders
  → Update local records
```

**Scopes needed:** `accounting.invoices`, `offline_access`

## Implementation Patterns

### Token Refresh Middleware

```javascript
class XeroClient {
  constructor(tokenStore) {
    this.tokenStore = tokenStore;
  }

  async request(method, path, tenantId, body = null) {
    let tokens = await this.tokenStore.get(tenantId);

    // Proactively refresh if token expires within 5 minutes
    if (tokens.expiresAt - Date.now() < 5 * 60 * 1000) {
      tokens = await this.refreshToken(tokens);
      await this.tokenStore.save(tenantId, tokens);
    }

    const response = await fetch(`https://api.xero.com/api.xro/2.0${path}`, {
      method,
      headers: {
        Authorization: `Bearer ${tokens.accessToken}`,
        'xero-tenant-id': tenantId,
        'Content-Type': 'application/json',
      },
      body: body ? JSON.stringify(body) : null,
    });

    if (response.status === 401) {
      // Token expired during request — refresh and retry once
      tokens = await this.refreshToken(tokens);
      await this.tokenStore.save(tenantId, tokens);
      return this.request(method, path, tenantId, body);
    }

    if (response.status === 429) {
      const retryAfter = parseInt(response.headers.get('Retry-After') || '5');
      await new Promise(r => setTimeout(r, retryAfter * 1000));
      return this.request(method, path, tenantId, body);
    }

    return response;
  }

  async refreshToken(tokens) {
    const response = await fetch('https://identity.xero.com/connect/token', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/x-www-form-urlencoded',
        Authorization: `Basic ${btoa(`${CLIENT_ID}:${CLIENT_SECRET}`)}`,
      },
      body: `grant_type=refresh_token&refresh_token=${tokens.refreshToken}`,
    });

    const data = await response.json();
    return {
      accessToken: data.access_token,
      refreshToken: data.refresh_token, // Always save the new refresh token
      expiresAt: Date.now() + data.expires_in * 1000,
    };
  }
}
```

### Event Queue Pattern

```javascript
// Webhook receiver — fast response, queue for processing
app.post('/webhooks/xero', express.raw({ type: 'application/json' }), (req, res) => {
  const signature = req.headers['x-xero-signature'];

  if (!verifySignature(req.body, signature, WEBHOOK_KEY)) {
    return res.status(401).send();
  }

  // Queue immediately, respond fast
  const payload = JSON.parse(req.body);
  eventQueue.addBatch(payload.events);
  res.status(200).send();
});

// Background worker — processes events from queue
class EventWorker {
  async processEvent(event) {
    // Deduplicate
    const eventKey = `${event.resourceId}:${event.eventType}:${event.eventDateUtc}`;
    if (await this.isDuplicate(eventKey)) return;

    // Fetch full resource
    const resource = await xeroClient.request(
      'GET',
      `/${event.eventCategory}s/${event.resourceId}`,
      event.tenantId
    );

    // Route to handler
    const handler = this.handlers[`${event.eventCategory}.${event.eventType}`];
    if (handler) await handler(resource, event);

    // Mark processed
    await this.markProcessed(eventKey);
  }
}
```

### Incremental Sync Pattern

```javascript
class IncrementalSync {
  async sync(tenantId) {
    const lastSync = await this.getLastSyncTime(tenantId);

    const headers = { 'If-Modified-Since': lastSync.toISOString() };
    const invoices = await xeroClient.request('GET', '/Invoices', tenantId);
    const contacts = await xeroClient.request('GET', '/Contacts', tenantId);

    // Process changes
    for (const invoice of invoices) {
      await this.upsertInvoice(tenantId, invoice);
    }
    for (const contact of contacts) {
      await this.upsertContact(tenantId, contact);
    }

    await this.setLastSyncTime(tenantId, new Date());
  }
}
```

### Bulk Operation Pattern

```javascript
// Batch invoices in groups of 50
async function createInvoicesBatch(invoices, tenantId) {
  const batches = [];
  for (let i = 0; i < invoices.length; i += 50) {
    batches.push(invoices.slice(i, i + 50));
  }

  const results = [];
  for (const batch of batches) {
    const response = await xeroClient.request(
      'POST', '/Invoices', tenantId,
      { Invoices: batch }
    );
    results.push(response);

    // Respect rate limits between batches
    await new Promise(r => setTimeout(r, 1000));
  }

  return results;
}
```

## Error Recovery Strategies

### Retry with Exponential Backoff
```javascript
async function withRetry(fn, maxRetries = 3) {
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error) {
      if (attempt === maxRetries - 1) throw error;

      const isRetryable = [429, 500, 502, 503, 504].includes(error.status);
      if (!isRetryable) throw error;

      const delay = Math.pow(2, attempt) * 1000 + Math.random() * 1000;
      await new Promise(r => setTimeout(r, delay));
    }
  }
}
```

### Dead Letter Queue
Events that fail after all retries go to a dead letter queue for manual investigation:
```
Event fails processing
  → Retry 3 times with backoff
  → If still failing → Move to dead letter queue
  → Alert operations team
  → Manual investigation and replay
```

## Scheduling Recommendations

| Workflow | Frequency | Method |
|----------|-----------|--------|
| Invoice sync | Real-time | Webhooks |
| Contact sync | Real-time | Webhooks |
| Payment reconciliation | Every 15 minutes | Scheduled poll |
| Overdue reminders | Daily at 9 AM | Cron job |
| Financial reports | Daily at midnight | Cron job |
| Full data reconciliation | Weekly | Cron job (with If-Modified-Since) |
| Token health check | Every 25 minutes | Cron job (refresh before 30-min expiry) |

## Environment Configuration

```env
# Xero App Credentials
XERO_CLIENT_ID=your_client_id
XERO_CLIENT_SECRET=your_client_secret
XERO_REDIRECT_URI=https://your-app.com/callback
XERO_WEBHOOK_KEY=your_webhook_signing_key

# Scopes (adjust based on workflow needs)
XERO_SCOPES=openid profile email offline_access accounting.invoices accounting.contacts accounting.payments.read

# Rate Limit Config
XERO_MAX_CONCURRENT=5
XERO_MIN_RATE_LIMIT_BUFFER=10
XERO_RETRY_MAX_ATTEMPTS=3
```
