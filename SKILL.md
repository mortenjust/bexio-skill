---
name: bexio
description: Bexio accounting software — API integration and help documentation for Swiss small business accounting. Use when the user needs to (1) interact with the Bexio API — invoices, contacts, journal entries, VAT, bank payments, or any CRUD operations, (2) understand how to do something in Bexio's UI — year-end closing, VAT filing, bank reconciliation, payroll, settings, (3) troubleshoot Bexio issues or find step-by-step instructions. Triggers on mentions of Bexio, bexio.com, "how do I in bexio", Swiss accounting workflows, or any Bexio-related questions.
---

# Bexio

Swiss small business accounting software — API reference and help documentation.

## Searching Bexio Help Documentation

348 help articles are indexed as a QMD collection named `bexio`. Search them to answer "how do I" questions about Bexio's UI and workflows:

```bash
qmd query "<search terms>" -c bexio -n 5 --md
```

Use `--full` to get complete article text. Use `qmd get <docid>` to read a specific article.

**When to search:** Any question about Bexio features, settings, UI navigation, year-end closing, VAT procedures, payroll, bank reconciliation, or troubleshooting. Search first, then synthesize the answer.

**Search tips:**
- Use natural language: `"how to close fiscal year"`
- Use domain terms: `"VAT settlement net tax rate"`
- For broad topics, search multiple queries

### Setup / Self-check

Before first use, verify the collection exists:

```bash
qmd collection list
```

If no `bexio` collection is listed, set it up from the `articles/` directory bundled with this skill:

```bash
qmd collection add .claude/skills/bexio/articles --name bexio --mask "*.md"
qmd embed
```

The `articles/` directory contains 348 markdown files crawled from https://help.bexio.com (English). Re-run `qmd update && qmd embed` if articles are re-crawled.

## API Reference

REST API base URL: `https://api.bexio.com`

## Authentication

Use `Authorization: Bearer {token}` header on all requests. Two methods:

1. **Personal Access Token (PAT)** — generate at https://developer.bexio.com for server-to-server use
2. **OAuth 2.0 Authorization Code Flow** — for apps acting on behalf of users

OAuth endpoints (issuer: `https://auth.bexio.com/realms/bexio`):
- Authorize: `https://auth.bexio.com/realms/bexio/protocol/openid-connect/auth`
- Token: `https://auth.bexio.com/realms/bexio/protocol/openid-connect/token`

All requests require `Accept: application/json`.

## API Conventions

- **Versioning**: Mix of `/2.0/` and `/3.0/` paths (check each endpoint)
- **Pagination**: `limit` (default 500, max 2000) + `offset` query params
- **Search**: `POST /resource/search` with body `[{"field":"name","value":"foo","criteria":"like"}]`
- **Search criteria**: `=`, `!=`, `like`, `not_like`, `is_null`, `not_null`, `>`, `<`, `>=`, `<=`
- **Rate limiting**: Check `RateLimit-Remaining` and `RateLimit-Reset` headers
- **Soft deletes**: Contacts are archived (restorable), most other deletes are permanent

## Accounting Workflow

For annual closing / tax filing, typical sequence:

1. Read chart of accounts — [accounting.md](references/accounting.md) `GET /2.0/accounts`
2. Check business/calendar years — [accounting.md](references/accounting.md)
3. Review journal entries — [accounting.md](references/accounting.md) `GET /3.0/accounting/journal`
4. Post manual entries — [accounting.md](references/accounting.md) `POST /3.0/accounting/manual_entries`
5. Review taxes and VAT periods — [accounting.md](references/accounting.md)
6. Pull invoices and bills — [invoices.md](references/invoices.md), [purchase.md](references/purchase.md)
7. Check bank payments — [banking.md](references/banking.md)

## Reference Files

Load the relevant reference when working with a specific domain:

| Domain | File | Endpoints | Key resources |
|--------|------|-----------|---------------|
| **Accounting** | [accounting.md](references/accounting.md) | 35 | Accounts, Manual Entries, Journal, Taxes, VAT, Currencies |
| **Banking** | [banking.md](references/banking.md) | 17 | Bank Accounts, IBAN/QR Payments, Payments v4 |
| **Purchase** | [purchase.md](references/purchase.md) | 26 | Bills, Expenses, Purchase Orders, Outgoing Payments |
| **Invoices** | [invoices.md](references/invoices.md) | 26 | Invoice CRUD, payments, reminders, PDF, email |
| **Quotes & Orders** | [quotes-orders.md](references/quotes-orders.md) | 32 | Quotes, Orders, Deliveries |
| **Positions** | [positions.md](references/positions.md) | 36 | Line items for all document types (item, text, subtotal, discount, pagebreak, sub) |
| **Contacts** | [contacts.md](references/contacts.md) | 40 | Contacts, Relations, Groups, Sectors, Addresses, Salutations, Titles |
| **Items** | [items.md](references/items.md) | 10 | Articles/products, Stock locations, Stock areas |
| **Projects** | [projects.md](references/projects.md) | 32 | Projects, Milestones, Work Packages, Timesheets |
| **Files** | [files.md](references/files.md) | 9 | File upload/download/search |
| **Payroll** | [payroll.md](references/payroll.md) | 10 | Employees, Absences, Paystub PDFs |
| **Other** | [other.md](references/other.md) | 41 | Company Profile, Countries, Languages, Notes, Payment Types, Permissions, Tasks, Units, Users |

## Common Patterns

### Fetch all with pagination
```bash
curl -H "Authorization: Bearer $TOKEN" -H "Accept: application/json" \
  "https://api.bexio.com/2.0/contact?limit=500&offset=0"
```

### Search
```bash
curl -X POST -H "Authorization: Bearer $TOKEN" -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '[{"field":"name_1","value":"Acme","criteria":"like"}]' \
  "https://api.bexio.com/2.0/contact/search"
```

### Create manual journal entry
```bash
curl -X POST -H "Authorization: Bearer $TOKEN" -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"type":"manual_single_entry","date":"2025-12-31","reference_nr":"MAN-001","entries":[{"debit_account_id":1,"credit_account_id":2,"amount":"1000.00","description":"Year-end adjustment"}]}' \
  "https://api.bexio.com/3.0/accounting/manual_entries"
```
