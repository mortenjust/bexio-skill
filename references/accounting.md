# Accounting

Base URL: `https://api.bexio.com`

Chart of accounts, fiscal years, currencies, manual journal entries, tax codes, VAT periods, and accounting reports.

## Accounts

### Fetch a list of accounts
`GET /2.0/accounts`
Fields: `limit`, `offset`
### Search Accounts
`POST /2.0/accounts/search`
Fields: `limit`, `offset`, `field`, `value`, `criteria`

## Account Groups

### Fetch a list of account groups
`GET /2.0/account_groups`
Fields: `limit`, `offset`

## Calendar Years

### Fetch a list of calendar years
`GET /3.0/accounting/calendar_years`
Fields: `limit`, `offset`
### Create calendar year.
`POST /3.0/accounting/calendar_years`
If only year is passed, the next year is created with the same settings as the year before; otherwise all parameters are required.
Fields: `year`, `is_vat_subject`, `is_annual_reporting`, `vat_accounting_method`, `vat_accounting_type`, `default_tax_income_id`, `default_tax_expense_id`
### Search calendar years
`POST /3.0/accounting/calendar_years/search`
For end date searches use "like" instead of "=" (equality requires format "2018-12-31 23:59:59").
Fields: `limit`, `offset`, `field`, `value`, `criteria`
### Fetch a calendar year
`GET /3.0/accounting/calendar_years/{calendar_year_id}`
Fields: `calendar_year_id`

## Business Years

### Fetch a list of business years
`GET /3.0/accounting/business_years`
Fields: `limit`, `offset`
### Fetch a business year
`GET /3.0/accounting/business_years/{business_year_id}`
Fields: `business_year_id`

## Currencies

### Fetch a list of currencies
`GET /3.0/currencies`
Fields: `limit`, `offset`, `embed`, `date`
### Create a currency
`POST /3.0/currencies`
Fields: `name`, `round_factor`
### Fetch a currency
`GET /3.0/currencies/{currency_id}`
Fields: `currency_id`
### Delete a currency
`DELETE /3.0/currencies/{currency_id}`
Fields: `currency_id`
### Update a currency
`PATCH /3.0/currencies/{currency_id}`
Fields: `currency_id`, `round_factor`
### Fetch exchange rates for currencies
`GET /3.0/currencies/{currency_id}/exchange_rates`
Fields: `currency_id`, `date`
### Fetch all possible currency codes
`GET /3.0/currencies/codes`
Returns all available currency codes (CHF, EUR, etc.).

## Manual Entries

### Fetch a list of manual entries
`GET /3.0/accounting/manual_entries`
Fields: `limit`, `offset`
### Create manual entry
`POST /3.0/accounting/manual_entries`
Fields: `type`, `date`, `reference_nr`, `entries`
### Update manual entry
`PUT /3.0/accounting/manual_entries/{manual_entry_id}`
Fields: `id`, `type`, `date`, `reference_nr`, `entries`
### Delete manual entry
`DELETE /3.0/accounting/manual_entries/{manual_entry_id}`
Also deletes connections between the entry and any linked files.
Fields: `manual_entry_id`
### Get next reference number
`GET /3.0/accounting/manual_entries/next_ref_nr`
### Fetch files of manual entry line
`GET /3.0/accounting/manual_entries/{manual_entry_id}/entries/{entry_id}/files`
Fields: `manual_entry_id`, `entry_id`, `limit`, `offset`
### Add file to manual entry line
`POST /3.0/accounting/manual_entries/{manual_entry_id}/entries/{entry_id}/files`
Fields: `manual_entry_id`, `entry_id`, `fileName`
### Fetch file of manual entry line
`GET /3.0/accounting/manual_entries/{manual_entry_id}/entries/{entry_id}/files/{file_id}`
Only for manual_single_entry and manual_group_entry types.
Fields: `manual_entry_id`, `entry_id`, `file_id`
### Delete connection between file and manual entry line
`DELETE /3.0/accounting/manual_entries/{manual_entry_id}/entries/{entry_id}/files/{file_id}`
Only for manual_single_entry and manual_group_entry types.
Fields: `manual_entry_id`, `entry_id`, `file_id`
### Fetch files of manual compound entry
`GET /3.0/accounting/manual_entries/{manual_entry_id}/files`
Fields: `manual_entry_id`, `limit`, `offset`
### Add file to manual compound entry
`POST /3.0/accounting/manual_entries/{manual_entry_id}/files`
Fields: `manual_entry_id`, `fileName`
### Fetch file of manual compound entry
`GET /3.0/accounting/manual_entries/{manual_entry_id}/files/{file_id}`
Fields: `manual_entry_id`, `file_id`
### Delete connection between file and manual compound entry
`DELETE /3.0/accounting/manual_entries/{manual_entry_id}/files/{file_id}`
Fields: `manual_entry_id`, `file_id`

## Reports

### Journal
`GET /3.0/accounting/journal`
Fetches all accounting journal bookings.
Fields: `from`, `to`, `account_uuid`, `limit`, `offset`

## Taxes

### Fetch a list of taxes
`GET /3.0/taxes`
Fields: `scope`, `date`, `types`, `limit`, `offset`
### Fetch a tax
`GET /3.0/taxes/{tax_id}`
Fields: `tax_id`
### Delete a tax
`DELETE /3.0/taxes/{tax_id}`
Taxes in use or assigned to digit 000 cannot be deleted (returns 409).
Fields: `tax_id`

## Vat Periods

### Fetch a list of vat periods
`GET /3.0/accounting/vat_periods`
Fields: `limit`, `offset`
### Fetch a vat period
`GET /3.0/accounting/vat_periods/{vat_period_id}`
Fields: `vat_period_id`
