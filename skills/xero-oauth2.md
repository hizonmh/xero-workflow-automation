# Xero OAuth2 Authentication

## Overview
Xero uses OAuth 2.0 for API authentication. All API calls require a valid access token obtained through the OAuth2 flow.

## Endpoints

| Purpose | URL |
|---------|-----|
| Authorization | `https://login.xero.com/identity/connect/authorize` |
| Token Exchange | `https://identity.xero.com/connect/token` |
| Connections | `https://api.xero.com/connections` |
| Revoke Token | `https://identity.xero.com/connect/revocation` |

## Supported Grant Types

### 1. Authorization Code Flow (Web Apps)
Standard server-side flow for web applications with a client secret.

```
GET https://login.xero.com/identity/connect/authorize
  ?response_type=code
  &client_id={CLIENT_ID}
  &redirect_uri={REDIRECT_URI}
  &scope={SCOPES}
  &state={RANDOM_STATE}
```

Token exchange:
```
POST https://identity.xero.com/connect/token
Content-Type: application/x-www-form-urlencoded
Authorization: Basic base64(client_id:client_secret)

grant_type=authorization_code
&code={AUTH_CODE}
&redirect_uri={REDIRECT_URI}
```

### 2. PKCE Flow (Mobile/Desktop Apps)
For native apps that cannot securely store a client secret.

1. Generate a `code_verifier` (43-128 character random string)
2. Create `code_challenge` = Base64URL(SHA256(code_verifier))
3. Include `code_challenge` and `code_challenge_method=S256` in authorization request
4. Include `code_verifier` in token exchange request (no client secret needed)

```
GET https://login.xero.com/identity/connect/authorize
  ?response_type=code
  &client_id={CLIENT_ID}
  &redirect_uri={REDIRECT_URI}
  &scope={SCOPES}
  &state={RANDOM_STATE}
  &code_challenge={CODE_CHALLENGE}
  &code_challenge_method=S256
```

### 3. Client Credentials Flow (Premium)
Machine-to-machine without user interaction. Premium integration option.

## Token Management

| Token | Lifetime | Notes |
|-------|----------|-------|
| Access Token | 30 minutes | Include as `Authorization: Bearer {token}` |
| Refresh Token | 60 days (unused) | Replace old refresh token with new one on each refresh |
| ID Token | N/A | Contains user identity claims (with `openid` scope) |

### Refreshing Tokens
```
POST https://identity.xero.com/connect/token
Content-Type: application/x-www-form-urlencoded
Authorization: Basic base64(client_id:client_secret)

grant_type=refresh_token
&refresh_token={REFRESH_TOKEN}
```

**Critical:** Always replace the stored refresh token with the new one returned. Unused refresh tokens expire after 60 days — the user must re-authorize if this happens.

### Token Storage Security
- Encrypt refresh tokens at rest using AES-128 or stronger (certification requirement)
- Never log or expose tokens in client-side code
- Store tokens server-side, never in localStorage/cookies

## Scopes

### Identity Scopes
| Scope | Purpose |
|-------|---------|
| `openid` | User identity (sub claim) |
| `profile` | User name information |
| `email` | User email address |
| `offline_access` | **Required** to receive a refresh token |

### Broad Scopes (Apps created before March 2, 2026 — deprecated September 2027)
| Scope | Access |
|-------|--------|
| `accounting.transactions` | Read/write invoices, bills, payments, bank transactions |
| `accounting.transactions.read` | Read-only transactions |
| `accounting.contacts` | Read/write contacts |
| `accounting.contacts.read` | Read-only contacts |
| `accounting.settings` | Read/write organisation settings |
| `accounting.settings.read` | Read-only settings |
| `accounting.attachments` | Read/write attachments |
| `accounting.attachments.read` | Read-only attachments |
| `accounting.reports.read` | Read financial reports |
| `accounting.journals.read` | Read journals |

### Granular Scopes (Required for apps created on/after March 2, 2026)

**Transaction Scopes:**
| Scope | Endpoints Covered |
|-------|-------------------|
| `accounting.invoices` / `.read` | Invoices, credit notes, linked transactions, purchase orders, quotes, repeating invoices, items |
| `accounting.payments` / `.read` | Payments, batch payments, overpayments, prepayments |
| `accounting.banktransactions` / `.read` | Bank transactions, bank transfers |
| `accounting.manualjournals` / `.read` | Manual journals |
| `accounting.classicexpenses` / `.read` | Expense claims, receipts |

**Report Scopes:**
| Scope | Report |
|-------|--------|
| `accounting.reports.aged.read` | Aged Payables/Receivables by Contact |
| `accounting.reports.balancesheets.read` | Balance Sheet |
| `accounting.reports.banksummary.read` | Bank Summary |
| `accounting.reports.executivesummary.read` | Executive Summary |
| `accounting.reports.profitandloss.read` | Profit and Loss |
| `accounting.reports.trialbalance.read` | Trial Balance |
| `accounting.reports.taxreports.read` | GST/BAS reports |

### Scope Migration Timeline
- **March 2, 2026:** New apps must use granular scopes
- **End of April 2026:** Xero assigns granular scopes to existing apps in developer portal
- **September 2027:** Broad scopes sunset for all apps
- **Important:** Existing connected users must explicitly re-authorize for new scope grants

## Multi-Tenancy

After authentication, call `GET https://api.xero.com/connections` to retrieve connected tenants. Include the `xero-tenant-id` header on all API calls:

```
GET https://api.xero.com/api.xro/2.0/Invoices
Authorization: Bearer {ACCESS_TOKEN}
xero-tenant-id: {TENANT_ID}
```

## Handling Disconnection
- Users can revoke access from Xero's Add-ons page at any time
- If a user's permissions change, the access token becomes invalid
- Handle `401 Unauthorized` gracefully — prompt user to re-authenticate
- No webhook notification for token revocation; detect on next API call

## Common Errors

| Error | Cause | Resolution |
|-------|-------|------------|
| `invalid_grant` | Expired or already-used auth code / refresh token | Re-authenticate the user |
| `invalid_client` | Wrong client_id or client_secret | Check app credentials |
| `unauthorized_client` | Wrong grant type for app type | Verify OAuth2 flow matches app config |
| `401 Unauthorized` | Expired or revoked access token | Refresh token or re-authenticate |

## Implementation Checklist
- [ ] Implement authorization code flow (or PKCE for native apps)
- [ ] Auto-refresh access tokens before expiry
- [ ] Replace refresh token on every refresh call
- [ ] Encrypt refresh tokens at rest (AES-128+)
- [ ] Handle token revocation gracefully
- [ ] Request minimum necessary scopes
- [ ] Use granular scopes for new apps (post March 2, 2026)
- [ ] Include `xero-tenant-id` header on all API calls
- [ ] Store `state` parameter and validate on callback (CSRF protection)
