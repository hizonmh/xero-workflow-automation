# Xero MCP Server Tools Reference

## Source
Provided by `@xeroapi/xero-mcp-server` — configured in `.mcp.json`.
Repository: https://github.com/XeroAPI/xero-mcp-server
Agent examples: https://github.com/XeroAPI/xero-agent-toolkit

## Authentication
The MCP server handles OAuth2 automatically using the `XERO_CLIENT_ID` and `XERO_CLIENT_SECRET` env vars (Custom Connection app) or a `XERO_CLIENT_BEARER_TOKEN`.

---

## Available Tools (65 total)

### Invoices
| Tool | Description |
|------|-------------|
| `list-invoices` | List/filter invoices |
| `create-invoice` | Create a new invoice |
| `update-invoice` | Update a draft invoice |

### Contacts
| Tool | Description |
|------|-------------|
| `list-contacts` | List/filter contacts |
| `create-contact` | Create a new contact |
| `update-contact` | Update an existing contact |
| `list-contact-groups` | List contact groups |

### Payments
| Tool | Description |
|------|-------------|
| `list-payments` | List/filter payments |
| `create-payment` | Record a new payment |

### Bank Transactions
| Tool | Description |
|------|-------------|
| `list-bank-transactions` | List bank transactions |
| `create-bank-transaction` | Create a bank transaction |
| `update-bank-transaction` | Update an existing bank transaction |

### Credit Notes
| Tool | Description |
|------|-------------|
| `list-credit-notes` | List credit notes |
| `create-credit-note` | Create a new credit note |
| `update-credit-note` | Update a draft credit note |

### Quotes
| Tool | Description |
|------|-------------|
| `list-quotes` | List quotes |
| `create-quote` | Create a new quote |
| `update-quote` | Update a draft quote |

### Items (Inventory)
| Tool | Description |
|------|-------------|
| `list-items` | List inventory items |
| `create-item` | Create a new item |
| `update-item` | Update an existing item |

### Manual Journals
| Tool | Description |
|------|-------------|
| `list-manual-journals` | List manual journals |
| `create-manual-journal` | Create a new manual journal |
| `update-manual-journal` | Update an existing manual journal |

### Accounts & Organisation
| Tool | Description |
|------|-------------|
| `list-accounts` | List chart of accounts |
| `list-organisation-details` | Get organisation info |
| `list-tax-rates` | List tax rates |

### Tracking Categories
| Tool | Description |
|------|-------------|
| `list-tracking-categories` | List tracking categories |
| `create-tracking-category` | Create a tracking category |
| `update-tracking-category` | Update a tracking category |
| `create-tracking-option` | Create an option within a category |
| `update-tracking-options` | Update tracking options |

### Reports
| Tool | Description |
|------|-------------|
| `list-profit-and-loss` | Profit & Loss report |
| `list-trial-balance` | Trial Balance report |
| `list-report-balance-sheet` | Balance Sheet report |
| `list-aged-receivables-by-contact` | Aged Receivables by contact |
| `list-aged-payables-by-contact` | Aged Payables by contact |

### Payroll — Employees
| Tool | Description |
|------|-------------|
| `list-payroll-employees` | List payroll employees |
| `list-payroll-employee-leave` | Get employee leave records |
| `list-payroll-employee-leave-balances` | Get employee leave balances |
| `list-payroll-employee-leave-types` | Get employee-specific leave types |

### Payroll — Leave
| Tool | Description |
|------|-------------|
| `list-payroll-leave-types` | List all available leave types |
| `list-payroll-leave-periods` | List leave period info |

### Payroll — Timesheets
| Tool | Description |
|------|-------------|
| `list-timesheets` | List timesheets |
| `get-payroll-timesheet` | Get specific timesheet details |
| `create-payroll-timesheet` | Create a new timesheet |
| `add-payroll-timesheet-line` | Add a line to a timesheet |
| `update-payroll-timesheet-line` | Update a timesheet line |
| `approve-payroll-timesheet` | Approve a submitted timesheet |
| `revert-payroll-timesheet` | Revert an approved timesheet |
| `delete-payroll-timesheet` | Delete a timesheet |

---

## Usage Patterns

### Natural Language → MCP Tool Mapping

| User says... | Tool to use |
|-------------|-------------|
| "Show me all unpaid invoices" | `list-invoices` (filter by status) |
| "Create an invoice for ABC Corp for $500" | `create-contact` (if new) → `create-invoice` |
| "Record a payment of $200 against invoice INV-001" | `list-invoices` (find ID) → `create-payment` |
| "What's our P&L this month?" | `list-profit-and-loss` |
| "Who owes us the most?" | `list-aged-receivables-by-contact` |
| "Add a new supplier called Smith's Plumbing" | `create-contact` |
| "Create a credit note for the returned goods" | `create-credit-note` |
| "Show me the balance sheet" | `list-report-balance-sheet` |
| "How much leave does John have?" | `list-payroll-employee-leave-balances` |
| "Log 8 hours for Monday on Jane's timesheet" | `add-payroll-timesheet-line` |

### Multi-Step Workflow Examples

**Invoice a new customer:**
```
1. create-contact (name, email, phone)
2. list-accounts (find revenue account code)
3. list-tax-rates (get correct tax rate)
4. create-invoice (contact, line items, account, tax)
```

**Payment reconciliation check:**
```
1. list-invoices (status=AUTHORISED, overdue)
2. list-aged-receivables-by-contact
3. list-payments (recent)
→ Compare and flag discrepancies
```

**Month-end reporting:**
```
1. list-profit-and-loss
2. list-report-balance-sheet
3. list-trial-balance
4. list-aged-receivables-by-contact
5. list-aged-payables-by-contact
→ Compile summary
```

**Timesheet approval flow:**
```
1. list-timesheets (status=submitted)
2. get-payroll-timesheet (review details)
3. approve-payroll-timesheet (or revert-payroll-timesheet)
```

---

## Required OAuth Scopes for MCP Tools

| Tool Category | Scopes Needed |
|---------------|---------------|
| Invoices | `accounting.invoices` |
| Contacts | `accounting.contacts` |
| Payments | `accounting.payments` |
| Bank Transactions | `accounting.banktransactions` |
| Manual Journals | `accounting.manualjournals` |
| Accounts/Settings/Tax | `accounting.settings` |
| Reports | `accounting.reports.*.read` (various) |
| Payroll | `payroll.employees`, `payroll.timesheets` |
| Attachments | `accounting.attachments` |

For Custom Connections, configure scopes in the Xero Developer Portal when creating the app.
