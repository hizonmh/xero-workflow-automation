# Xero Accounting API Reference

## Base URL
```
https://api.xero.com/api.xro/2.0/
```

## Required Headers
```
Authorization: Bearer {ACCESS_TOKEN}
xero-tenant-id: {TENANT_ID}
Content-Type: application/json
Accept: application/json
```

## Core Endpoints

### Invoices
**Scope:** `accounting.transactions` (broad) or `accounting.invoices` (granular)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/Invoices` | List invoices (supports paging, filtering, `summaryOnly`) |
| GET | `/Invoices/{InvoiceID}` | Get single invoice |
| POST | `/Invoices` | Create or update invoices (up to 50 per request) |
| PUT | `/Invoices` | Create invoices |
| POST | `/Invoices/{InvoiceID}` | Update specific invoice |
| GET | `/Invoices/{InvoiceID}/OnlineInvoice` | Get online invoice URL |
| POST | `/Invoices/{InvoiceID}/Email` | Email an invoice |
| PUT | `/Invoices/{InvoiceID}/Attachments/{FileName}` | Upload attachment |
| GET | `/Invoices/{InvoiceID}/History` | Get invoice history |

**Invoice Statuses:** DRAFT, SUBMITTED, AUTHORISED, PAID, VOIDED, DELETED

**Invoice Types:** ACCPAY (bills/accounts payable), ACCREC (sales invoices/accounts receivable)

### Contacts
**Scope:** `accounting.contacts`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/Contacts` | List contacts (supports paging, filtering, `summaryOnly`) |
| GET | `/Contacts/{ContactID}` | Get single contact |
| POST | `/Contacts` | Create or update contacts |
| PUT | `/Contacts` | Create contacts |
| PUT | `/Contacts/{ContactID}/Attachments/{FileName}` | Upload attachment |
| GET | `/Contacts/{ContactID}/History` | Get contact history |

**Contact Statuses:** ACTIVE, ARCHIVED, GDPRREQUEST

### Payments
**Scope:** `accounting.transactions` (broad) or `accounting.payments` (granular)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/Payments` | List payments (supports paging, filtering) |
| GET | `/Payments/{PaymentID}` | Get single payment |
| PUT | `/Payments` | Create single or multiple payments, refunds |
| POST | `/Payments/{PaymentID}` | Delete a payment (set Status=DELETED) |
| GET | `/Payments/{PaymentID}/History` | Get payment history |

### Bank Transactions
**Scope:** `accounting.transactions` (broad) or `accounting.banktransactions` (granular)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/BankTransactions` | List bank transactions (supports paging) |
| GET | `/BankTransactions/{BankTransactionID}` | Get single bank transaction |
| POST | `/BankTransactions` | Create or update bank transactions |
| PUT | `/BankTransactions` | Create bank transactions |

**Types:** RECEIVE (money in), SPEND (money out), RECEIVE-OVERPAYMENT, RECEIVE-PREPAYMENT, SPEND-OVERPAYMENT, SPEND-PREPAYMENT

### Bank Transfers
**Scope:** `accounting.banktransactions`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/BankTransfers` | List bank transfers |
| GET | `/BankTransfers/{BankTransferID}` | Get single bank transfer |
| PUT | `/BankTransfers` | Create bank transfer |

### Accounts
**Scope:** `accounting.settings`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/Accounts` | List chart of accounts |
| GET | `/Accounts/{AccountID}` | Get single account |
| PUT | `/Accounts` | Create account |
| POST | `/Accounts/{AccountID}` | Update account |
| DELETE | `/Accounts/{AccountID}` | Delete account |

**Account Types:** BANK, CURRENT, CURRLIAB, DEPRECIATN, DIRECTCOSTS, EQUITY, EXPENSE, FIXED, INVENTORY, LIABILITY, NONCURRENT, OTHERINCOME, OVERHEADS, PREPAYMENT, REVENUE, SALES, TERMLIAB, PAYGLIABILITY, SUPERANNUATIONEXPENSE, SUPERANNUATIONLIABILITY, WAGESEXPENSE

### Credit Notes
**Scope:** `accounting.invoices`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/CreditNotes` | List credit notes |
| GET | `/CreditNotes/{CreditNoteID}` | Get single credit note |
| POST | `/CreditNotes` | Create or update credit notes |
| PUT | `/CreditNotes` | Create credit notes |
| PUT | `/CreditNotes/{CreditNoteID}/Allocations` | Allocate credit note |

### Purchase Orders
**Scope:** `accounting.invoices`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/PurchaseOrders` | List purchase orders |
| GET | `/PurchaseOrders/{PurchaseOrderID}` | Get single purchase order |
| POST | `/PurchaseOrders` | Create or update purchase orders |
| PUT | `/PurchaseOrders` | Create purchase orders |

### Quotes
**Scope:** `accounting.invoices`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/Quotes` | List quotes |
| GET | `/Quotes/{QuoteID}` | Get single quote |
| POST | `/Quotes` | Create or update quotes |
| PUT | `/Quotes` | Create quotes |

### Items
**Scope:** `accounting.invoices`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/Items` | List inventory items |
| GET | `/Items/{ItemID}` | Get single item |
| POST | `/Items` | Create or update items |
| PUT | `/Items` | Create items |
| DELETE | `/Items/{ItemID}` | Delete item |

### Manual Journals
**Scope:** `accounting.manualjournals`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/ManualJournals` | List manual journals |
| GET | `/ManualJournals/{ManualJournalID}` | Get single journal |
| POST | `/ManualJournals` | Create or update journals |
| PUT | `/ManualJournals` | Create journals |

### Journals (Read-Only)
**Scope:** `accounting.journals.read`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/Journals` | List all journal entries (manual + system) |
| GET | `/Journals/{JournalID}` | Get single journal entry |

### Expense Claims
**Scope:** `accounting.classicexpenses`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/ExpenseClaims` | List expense claims |
| POST | `/ExpenseClaims` | Create or update expense claims |
| PUT | `/ExpenseClaims` | Create expense claims |

### Reports (Read-Only)
**Scope:** Various `accounting.reports.*.read` granular scopes

| Method | Endpoint | Granular Scope |
|--------|----------|----------------|
| GET | `/Reports/BalanceSheet` | `accounting.reports.balancesheets.read` |
| GET | `/Reports/ProfitAndLoss` | `accounting.reports.profitandloss.read` |
| GET | `/Reports/TrialBalance` | `accounting.reports.trialbalance.read` |
| GET | `/Reports/BankSummary` | `accounting.reports.banksummary.read` |
| GET | `/Reports/ExecutiveSummary` | `accounting.reports.executivesummary.read` |
| GET | `/Reports/AgedPayablesByContact` | `accounting.reports.aged.read` |
| GET | `/Reports/AgedReceivablesByContact` | `accounting.reports.aged.read` |
| GET | `/Reports/BudgetSummary` | `accounting.reports.read` (broad) |

### Other Endpoints

| Endpoint | Scope | Description |
|----------|-------|-------------|
| `/Organisation` | `accounting.settings` | Get organisation details |
| `/Users` | `accounting.settings` | List users |
| `/TaxRates` | `accounting.settings` | List/create tax rates |
| `/Currencies` | `accounting.settings` | List/create currencies |
| `/BrandingThemes` | `accounting.settings` | List branding themes |
| `/TrackingCategories` | `accounting.settings` | List/manage tracking categories |
| `/BatchPayments` | `accounting.payments` | Create batch payments |
| `/Overpayments` | `accounting.payments` | List/allocate overpayments |
| `/Prepayments` | `accounting.payments` | List/allocate prepayments |
| `/RepeatingInvoices` | `accounting.invoices` | List repeating invoices |
| `/LinkedTransactions` | `accounting.invoices` | Manage linked transactions |

## HTTP Methods Convention
- **GET** — Retrieve resources (supports filtering, paging, `If-Modified-Since`)
- **PUT** — Create new resources
- **POST** — Create or update resources (upsert)
- **DELETE** — Delete resources (limited endpoints)

## Pagination
Supported on: Invoices, Contacts, Bank Transactions, Manual Journals, and others.

```
GET /Invoices?page=1
```
- Returns 100 records per page
- Increment `page` until fewer than 100 records are returned

## Filtering
Use the `where` parameter with OData-style filtering:
```
GET /Invoices?where=Status=="AUTHORISED"
GET /Contacts?where=Name.Contains("Smith")
GET /Invoices?where=Date>=DateTime(2024,01,01)
```

## Modified Since
Use `If-Modified-Since` header to get only records changed after a date:
```
If-Modified-Since: 2024-01-01T00:00:00
```

## SummaryOnly Parameter
For lightweight responses (no line items):
```
GET /Invoices?summaryOnly=true
```

## Bulk Operations
- POST up to **50 records** per request
- Max request size: **3.5 MB**
- Each bulk request counts as **1 API call** regardless of record count

## Response Format
```json
{
  "Invoices": [
    {
      "InvoiceID": "uuid",
      "InvoiceNumber": "INV-001",
      "Type": "ACCREC",
      "Status": "AUTHORISED",
      "Contact": { "ContactID": "uuid", "Name": "..." },
      "Date": "/Date(1234567890000)/",
      "DueDate": "/Date(1234567890000)/",
      "LineItems": [...],
      "Total": 100.00,
      "AmountDue": 100.00,
      "CurrencyCode": "NZD"
    }
  ]
}
```

## Date Format
Xero uses Microsoft JSON date format: `/Date(milliseconds)/`
- Parse: extract milliseconds, create Date object
- Some endpoints also accept ISO 8601 format (yyyy-MM-dd)

## Error Responses

| HTTP Status | Meaning |
|-------------|---------|
| 400 | Bad request / validation error |
| 401 | Unauthorized — token expired or invalid |
| 403 | Forbidden — insufficient scopes |
| 404 | Resource not found |
| 405 | Method not allowed |
| 429 | Rate limit exceeded |
| 500 | Internal server error (retry with backoff) |

Validation errors return detailed messages:
```json
{
  "ErrorNumber": 10,
  "Type": "ValidationException",
  "Message": "A validation exception occurred",
  "Elements": [
    {
      "ValidationErrors": [
        { "Message": "Email address is not valid" }
      ]
    }
  ]
}
```
