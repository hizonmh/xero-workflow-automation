# Xero API Best Practices & Certification

## Rate Limits

| Limit | Threshold | Reset |
|-------|-----------|-------|
| Concurrent requests | 5 per connection | Rolling |
| Per-minute (per connection) | 60 calls | Rolling 60-second window |
| Per-day (per connection) | 5,000 calls | Midnight UTC |
| App-wide per-minute | 10,000 calls across all connections | Rolling 60-second window |

**Key:** Rate limits apply per connection (one Xero org connected to your app). Two orgs = 10,000 daily calls total.

### Rate Limit Headers
Every API response includes:
```
X-DayLimit-Remaining: 4950
X-MinLimit-Remaining: 55
X-AppMinLimit-Remaining: 9800
```

### Handling 429 Too Many Requests
```javascript
async function xeroApiCall(url, options, retries = 3) {
  for (let i = 0; i < retries; i++) {
    const response = await fetch(url, options);

    if (response.status === 429) {
      const retryAfter = parseInt(response.headers.get('Retry-After') || '5');
      await new Promise(resolve => setTimeout(resolve, retryAfter * 1000));
      continue;
    }

    return response;
  }
  throw new Error('Rate limit exceeded after retries');
}
```

### Rate Limit Best Practices
- Monitor `X-MinLimit-Remaining` and throttle when low
- Implement exponential backoff for 429 errors
- Batch operations to reduce call count (50 records/request)
- Use `summaryOnly=true` when line items aren't needed
- Use `If-Modified-Since` to fetch only changed records
- Use webhooks instead of polling where possible

## API Call Efficiency

### Batch Operations
- Create up to **50 records** in a single POST/PUT request
- Each batch counts as **1 API call** regardless of record count
- Max request size: **3.5 MB**
- Typical recommendation: ~1,000 invoices/purchases per month for optimal performance

### Pagination
```javascript
async function fetchAllInvoices(accessToken, tenantId) {
  let page = 1;
  let allInvoices = [];

  while (true) {
    const response = await fetch(
      `https://api.xero.com/api.xro/2.0/Invoices?page=${page}`,
      { headers: { Authorization: `Bearer ${accessToken}`, 'xero-tenant-id': tenantId } }
    );
    const data = await response.json();

    allInvoices = allInvoices.concat(data.Invoices);

    if (data.Invoices.length < 100) break; // Last page
    page++;
  }

  return allInvoices;
}
```

### Incremental Sync with If-Modified-Since
```javascript
// Only fetch records changed since last sync
const response = await fetch('https://api.xero.com/api.xro/2.0/Invoices', {
  headers: {
    Authorization: `Bearer ${accessToken}`,
    'xero-tenant-id': tenantId,
    'If-Modified-Since': lastSyncDate.toISOString()
  }
});
```

### Filtering with `where` Parameter
```
// Reduce payload size with targeted queries
GET /Invoices?where=Status=="AUTHORISED"&&Type=="ACCREC"
GET /Contacts?where=IsCustomer==true
GET /Invoices?where=Date>=DateTime(2024,01,01)&&Date<=DateTime(2024,12,31)
```

## Certification Requirements

### Certification Checkpoints
Apps must pass these checkpoints for Xero App Store listing:

1. **Sign Up with Xero** — OAuth2 connection flow works correctly
2. **Xero App Store** — Listing metadata, screenshots, descriptions
3. **Connection** — Proper connect/disconnect handling
4. **Branding & Naming** — Follows Xero brand guidelines
5. **Scopes** — Requests minimum necessary scopes
6. **Error Handling** — Graceful error handling for all error types
7. **Data Integrity** — Correct data mapping and handling
8. **Account & Payment Mapping** — Correct account code usage
9. **Taxes** — Correct tax rate handling per region

### Connection Requirements
- Handle user-initiated disconnection from Xero's Add-ons page
- Detect revoked tokens (401 responses) and prompt re-authentication
- Support connecting to multiple Xero organisations
- Provide a clear "Connect to Xero" button

### Error Handling Requirements

| Error Type | Required Handling |
|------------|-------------------|
| Validation errors (400) | Display meaningful messages to users |
| Auth errors (401) | Automatic token refresh; re-auth prompt if refresh fails |
| Forbidden (403) | Inform user about insufficient permissions |
| Not found (404) | Handle deleted/archived resources gracefully |
| Rate limits (429) | Automatic retry with backoff |
| Server errors (500) | Retry with exponential backoff; notify user after repeated failures |

### Token Security Requirements
- Encrypt refresh tokens at rest using **AES-128 or stronger**
- Never expose tokens in client-side code or logs
- Store tokens server-side only
- Use OAuth 2.0 (OAuth 1.0a is not compliant)

### Scope Requirements
- Request the **minimum necessary scopes** for your use case
- Use **granular scopes** for apps created on/after March 2, 2026
- Migrate existing apps to granular scopes before September 2027

## Data Integrity Best Practices

### Idempotency
- Use unique identifiers to prevent duplicate record creation
- Check for existing records before creating new ones
- Handle duplicate webhook events gracefully

### Currency Handling
- Always specify `CurrencyCode` for multi-currency organisations
- Use `CurrencyRate` when creating foreign currency transactions
- Don't assume the organisation's base currency

### Date Handling
- Parse Xero's Microsoft JSON date format: `/Date(milliseconds)/`
- Be timezone-aware — Xero stores dates in the organisation's timezone
- Use ISO 8601 format when sending dates

### Tax Handling
- Fetch tax rates from `/TaxRates` — don't hardcode
- Tax rules vary by region (AU GST, NZ GST, UK VAT, US Sales Tax)
- Test with organisations from different regions

## App Connection Limits

| App Type | Max Connected Organisations |
|----------|----------------------------|
| Uncertified | 25 |
| Certified | Unlimited |

## Monitoring Checklist
- [ ] Monitor rate limit headers on every response
- [ ] Log and alert on repeated 429 errors
- [ ] Track token refresh success/failure rates
- [ ] Monitor webhook delivery health
- [ ] Set up alerts for elevated error rates
- [ ] Track API call usage vs. daily limits
