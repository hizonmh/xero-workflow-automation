# Xero Prompt Library — Integration Blueprints

Source: https://github.com/XeroAPI/xero-prompt-library

A collection of battle-tested architecture patterns for building Xero-integrated applications. Each blueprint includes tech stack, data models, API endpoints, auth flow, and implementation steps.

---

## Blueprint Index

### Python

| Blueprint | Stack | Xero Endpoints | Key Pattern |
|-----------|-------|-----------------|-------------|
| **E-commerce (Django)** | Django, Celery, Redis, PostgreSQL | Invoices, Items, Contacts, Payments | Shopify→Xero sync with SKU mapping, idempotent invoice creation, multi-currency |
| **E-commerce (Flask)** | Flask | Invoices, Items, Contacts | Lightweight e-commerce integration |
| **Payroll (Django+Celery)** | Django 4+, Celery, Redis, PostgreSQL, Docker | Employees, Payslips, Timesheets, LeaveApplications | AU payroll compliance, award calculations, STP reporting, biometric clock integration |
| **Time Tracking (Vue+FastAPI)** | Vue.js 3, FastAPI, PostgreSQL, WebSockets | Invoices, Projects, Contacts, TrackingCategories | Timesheet→draft invoice generation, real-time team availability, row-level security |

### JavaScript / TypeScript

| Blueprint | Stack | Xero Endpoints | Key Pattern |
|-----------|-------|-----------------|-------------|
| **POS (React+Node)** | React 18, Node/Express, PostgreSQL, Redis Queue | Invoices, Items, TrackingCategories, PurchaseOrders | Multi-store offline-first POS, end-of-day batch invoicing, auto-reorder at thresholds |
| **ERP (Angular)** | Angular | Full accounting suite | Enterprise resource planning |
| **Real Estate (Next.js)** | Next.js | Invoices, Contacts | Property management platform |

### Mobile

| Blueprint | Stack | Xero Endpoints | Key Pattern |
|-----------|-------|-----------------|-------------|
| **Expense Tracker (React Native)** | React Native, Node.js, SQLite, Google Vision, Firebase | Invoices, Attachments, Currencies, Contacts | OCR receipt scanning, offline-first with sync, PKCE auth, mileage GPS tracking |
| **Invoice Scanner (Flutter)** | Flutter | Invoices, Attachments | Mobile invoice capture and upload |
| **POS (Kotlin)** | Kotlin | Invoices, Items, Payments | Android native POS |

### Other Languages

| Blueprint | Stack | Xero Endpoints | Key Pattern |
|-----------|-------|-----------------|-------------|
| **Dashboard (Blazor/.NET)** | Blazor, .NET | Reports, Invoices, Contacts | Financial dashboard |
| **Invoicing (Laravel/PHP)** | Laravel | Invoices, Contacts, Payments | PHP invoicing system |
| **Accounts Payable (Symfony)** | Symfony | Invoices (ACCPAY), Payments | Bill management workflow |
| **CRM (Rails)** | Ruby on Rails | Contacts, Invoices | Customer relationship management |
| **Transaction Processor (Rust)** | Rust | BankTransactions, Payments | High-performance transaction processing |
| **Webhook Processor (Go)** | Go, Gin, Kafka, EventStore, PostgreSQL | Webhooks, Connections | Event sourcing, CQRS, circuit breakers, Kubernetes-ready |

---

## Common Architecture Patterns Across Blueprints

### 1. Dual Sync (Polling + Webhooks)
Used by: Django E-commerce, POS, Webhook Processor

```
Webhooks → Real-time event capture (immediate)
Celery/Cron → Batch polling fallback (every 15 min)
Reconciliation → Weekly full sync to catch drift
```

### 2. Offline-First with Queue Sync
Used by: POS (React), Expense Tracker (React Native)

```
User action → Store locally (IndexedDB / SQLite)
  → On reconnect: Queue sync to Xero
  → Conflict resolution: server timestamp wins
  → Retry with exponential backoff
```

### 3. SKU / Item Code Mapping
Used by: Django E-commerce, POS

```
External System         Mapping Table          Xero
─────────────          ─────────────          ────
SKU: "WIDGET-01"  →  xero_item_code: "WDG"  →  /Items
product_id: 123   →  xero_contact_id: uuid  →  /Contacts
order_id: 456     →  xero_invoice_id: uuid  →  /Invoices
```

### 4. End-of-Day Batch Invoicing
Used by: POS (React+Node)

```
Individual sales throughout the day
  → Aggregate by store/location at close
  → Create ONE summary invoice per location per day
  → Assign TrackingCategory for store dimension
  → Minimizes API calls (1 invoice vs hundreds)
```

### 5. Timesheet → Invoice Generation
Used by: Time Tracking (Vue+FastAPI), Payroll (Django)

```
Time entries approved
  → Group by client/project
  → Calculate: hours × hourly rate
  → Apply overtime rules if applicable
  → Generate draft invoice in Xero
  → Attach timesheet report as PDF
```

### 6. Receipt OCR → Expense Bill
Used by: Expense Tracker (React Native), Invoice Scanner (Flutter)

```
Camera capture → Compress image
  → OCR (Google Vision / AWS Textract)
  → Extract: vendor, amount, date, currency
  → User confirms/edits
  → Create ACCPAY invoice in Xero
  → Attach receipt image via /Attachments
```

### 7. Event Sourcing + CQRS
Used by: Webhook Processor (Go)

```
Xero Webhook → Verify HMAC-SHA256
  → Publish to Kafka topic
  → Event Store (append-only log)
  → Read Model (PostgreSQL denormalized views)
  → Query API serves read model
  → Circuit breaker protects Xero API calls
```

### 8. Multi-Tenant Store Tracking
Used by: POS, ERP

```
Create TrackingCategory: "Store Location"
  → Options: "Store A", "Store B", "Store C"
  → Every invoice/transaction tagged with store
  → P&L filterable by location
  → Enables per-store reporting in Xero
```

---

## Data Model Patterns

### Sync State Tracking
Every integration needs a sync log:
```
SyncLog:
  id: UUID
  entity_type: "invoice" | "contact" | "payment"
  external_id: string        # ID in external system
  xero_id: UUID              # ID in Xero
  sync_status: "pending" | "synced" | "failed" | "conflict"
  last_synced_at: datetime
  error_message: string?
  idempotency_key: string    # Prevent duplicate creates
  retry_count: int
```

### Entity Mapping Table
```
EntityMapping:
  external_system: string    # "shopify", "square", etc.
  external_id: string        # SKU, order ID, customer ID
  xero_entity_type: string   # "contact", "item", "invoice"
  xero_entity_id: UUID
  created_at: datetime
  updated_at: datetime
```

---

## Auth Patterns by App Type

| App Type | OAuth Flow | Token Storage | Refresh Strategy |
|----------|-----------|---------------|------------------|
| Web server | Authorization Code | Encrypted DB (AES-128+) | Background job before expiry |
| Mobile app | PKCE | Secure Keychain/Keystore | On 401 response |
| Backend service | Custom Connection | Environment variables | Auto via SDK |
| Multi-tenant SaaS | Authorization Code | Per-tenant encrypted DB | Per-tenant background refresh |

---

## Choosing a Blueprint

**"I need to sync orders/sales to Xero"**
→ E-commerce (Django or Flask) or POS (React+Node)

**"I need to track time and auto-invoice clients"**
→ Time Tracking (Vue+FastAPI)

**"I need payroll with AU compliance"**
→ Payroll (Django+Celery)

**"I need mobile expense capture"**
→ Expense Tracker (React Native) or Invoice Scanner (Flutter)

**"I need real-time webhook processing at scale"**
→ Webhook Processor (Go)

**"I need a financial dashboard"**
→ Dashboard (Blazor) or use the Reports MCP tools directly

**"I need a CRM with accounting"**
→ CRM (Rails) or ERP (Angular)
