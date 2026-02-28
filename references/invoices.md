# Invoices

Base URL: `https://api.bexio.com`

Invoice CRUD, status management, payments, reminders, PDF generation, and email sending.

## Invoices

### Fetch a list of invoices
`GET /2.0/kb_invoice`
Fields: `order_by`, `limit`, `offset`
### Create invoice
`POST /2.0/kb_invoice`
Fields: `document_nr`, `title`, `contact_id`, `contact_sub_id`, `user_id`, `pr_project_id`, `logopaper_id`, `language_id`, `bank_account_id`, `currency_id`, `payment_type_id`, `header`, `footer`, `mwst_type`, `mwst_is_net`, `show_position_taxes`, `is_valid_from`, `is_valid_to`, `contact_address_manual`, `reference`, `api_reference`, `template_slug`, `positions`
### Search invoices
`POST /2.0/kb_invoice/search`
Fields: `order_by`, `limit`, `offset`, `field`, `value`, `criteria`
### Fetch an invoice
`GET /2.0/kb_invoice/{invoice_id}`
Fields: `invoice_id`
### Edit an invoice
`POST /2.0/kb_invoice/{invoice_id}`
Fields: `invoice_id`, `document_nr`, `title`, `contact_id`, `contact_sub_id`, `user_id`, `pr_project_id`, `logopaper_id`, `language_id`, `bank_account_id`, `currency_id`, `payment_type_id`, `header`, `footer`, `mwst_type`, `mwst_is_net`, `show_position_taxes`, `is_valid_from`, `is_valid_to`, `contact_address_manual`, `reference`, `api_reference`, `template_slug`
### Delete an invoice
`DELETE /2.0/kb_invoice/{invoice_id}`
Fields: `invoice_id`
### Show PDF
`GET /2.0/kb_invoice/{invoice_id}/pdf`
Fields: `invoice_id`, `logopaper`
### Copy a invoice
`POST /2.0/kb_invoice/{invoice_id}/copy`
Fields: `invoice_id`, `contact_id`, `contact_sub_id`, `is_valid_from`, `title`
### Issue an invoice
`POST /2.0/kb_invoice/{invoice_id}/issue`
Invoice must be in draft status.
Fields: `invoice_id`
### Sets issued invoice to draft
`POST /2.0/kb_invoice/{invoice_id}/revert_issue`
Fields: `invoice_id`
### Cancel an invoice
`POST /2.0/kb_invoice/{invoice_id}/cancel`
Cancels an already issued invoice.
Fields: `invoice_id`
### Mark invoice as sent
`POST /2.0/kb_invoice/{invoice_id}/mark_as_sent`
Fields: `invoice_id`
### Send an invoice
`POST /2.0/kb_invoice/{invoice_id}/send`
Sends invoice by email.
Fields: `invoice_id`, `recipient_email`, `subject`, `message`, `mark_as_open`, `attach_pdf`
### Fetch a list of payments
`GET /2.0/kb_invoice/{invoice_id}/payment`
Fields: `invoice_id`, `limit`, `offset`
### Create payment
`POST /2.0/kb_invoice/{invoice_id}/payment`
Fields: `invoice_id`, `date`, `value`, `bank_account_id`, `payment_service_id`
### Fetch a payment
`GET /2.0/kb_invoice/{invoice_id}/payment/{payment_id}`
Fields: `invoice_id`, `payment_id`
### Delete a payment
`DELETE /2.0/kb_invoice/{invoice_id}/payment/{payment_id}`
Fields: `invoice_id`, `payment_id`
### Fetch a list of reminders
`GET /2.0/kb_invoice/{invoice_id}/kb_reminder`
Fields: `invoice_id`
### Create reminder
`POST /2.0/kb_invoice/{invoice_id}/kb_reminder`
Fields: `invoice_id`
### Search invoice reminders
`POST /2.0/kb_invoice/{invoice_id}/kb_reminder/search`
Fields: `invoice_id`, `field`, `value`, `criteria`
### Fetch a reminder
`GET /2.0/kb_invoice/{invoice_id}/kb_reminder/{reminder_id}`
Fields: `invoice_id`, `reminder_id`
### Delete a reminder
`DELETE /2.0/kb_invoice/{invoice_id}/kb_reminder/{reminder_id}`
Deletes the most recent reminder.
Fields: `invoice_id`, `reminder_id`
### Mark reminder as sent
`POST /2.0/kb_invoice/{invoice_id}/kb_reminder/{reminder_id}/mark_as_sent`
Fields: `invoice_id`, `reminder_id`
### Mark reminder as unsent
`POST /2.0/kb_invoice/{invoice_id}/kb_reminder/{reminder_id}/mark_as_unsent`
Fields: `invoice_id`, `reminder_id`
### Send a reminder
`POST /2.0/kb_invoice/{invoice_id}/kb_reminder/{reminder_id}/send`
Sends reminder by email.
Fields: `invoice_id`, `reminder_id`, `recipient_email`, `subject`, `message`
### Show reminder PDF
`GET /2.0/kb_invoice/{invoice_id}/kb_reminder/{reminder_id}/pdf`
Fields: `invoice_id`, `reminder_id`, `logopaper`
