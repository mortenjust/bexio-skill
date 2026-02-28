# Banking

Base URL: `https://api.bexio.com`

Bank accounts, IBAN payments, QR payments, and payment management. Note: several v3 endpoints are deprecated in favor of v4.

## Bank Accounts

### Fetch a list of bank accounts
`GET /3.0/banking/accounts`
Fields: `limit`, `offset`
### Fetch a single bank account
`GET /3.0/banking/accounts/{bank_account_id}`
Fields: `bank_account_id`

## IBAN Payments

### Create IBAN payment  Deprecated
`POST /3.0/banking/bank_accounts/{bank_account_id}/iban_payments`
Fields: `bank_account_id`, `instructed_amount`, `recipient`, `iban`, `execution_date`, `is_salary_payment`, `is_editing_restricted`, `message`, `allowance_type`
### Get IBAN payment  Deprecated
`GET /3.0/banking/bank_accounts/{bank_account_id}/iban_payments/{payment_id}`
Fields: `bank_account_id`, `payment_id`
### Update IBAN payment  Deprecated
`PATCH /3.0/banking/bank_accounts/{bank_account_id}/iban_payments/{payment_id}`
Fields: `bank_account_id`, `payment_id`, `iban`, `id`, `instructed_amount`, `recipient`, `execution_date`, `is_salary_payment`, `is_editing_restricted`, `message`, `allowance_type`

## QR Payments

### Create QR payment  Deprecated
`POST /3.0/banking/bank_accounts/{bank_account_id}/qr_payments`
Fields: `bank_account_id`, `instructed_amount`, `recipient`, `iban`, `qr_reference_nr`, `additional_information`, `is_editing_restricted`, `execution_date`
### Get QR payment  Deprecated
`GET /3.0/banking/bank_accounts/{bank_account_id}/qr_payments/{payment_id}`
Fields: `bank_account_id`, `payment_id`
### Update QR payment  Deprecated
`PATCH /3.0/banking/bank_accounts/{bank_account_id}/qr_payments/{payment_id}`
Fields: `bank_account_id`, `payment_id`, `iban`, `id`, `instructed_amount`, `recipient`, `qr_reference_nr`, `additional_information`, `is_editing_restricted`, `execution_date`

## Payments

### Fetch a list of payments  Deprecated
`GET /3.0/banking/payments`
Fields: `from`, `to`, `bill_id`, `limit`, `offset`
### Cancel a payment  Deprecated
`POST /3.0/banking/payments/{payment_id}/cancel`
Only when status is "downloaded", "transferred" or "error".
Fields: `payment_id`
### Delete a payment  Deprecated
`DELETE /3.0/banking/payments/{payment_id}`
Only when status is "open".
Fields: `payment_id`
### Fetch a list of all payments
`GET /4.0/banking/payments`
Fields: `filter-by`, `page`, `per-page`
### Create a payment
`POST /4.0/banking/payments`
Fields: `account_id`, `allowance`, `amount`, `currency`, `execution_date`, `is_salary`, `recipient`, `type`, `is_editing_restricted`, `message`
### Get a payment
`GET /4.0/banking/payments/{payment_id}`
Fields: `payment_id`
### Update a payment
`PUT /4.0/banking/payments/{payment_id}`
Fields: `payment_id`, `allowance`, `amount`, `currency`, `execution_date`, `is_salary`, `recipient`, `is_editing_restricted`, `message`
### Delete a payment
`DELETE /4.0/banking/payments/{payment_id}`
Fields: `payment_id`
### Cancel a payment
`POST /4.0/banking/payments/{payment_id}/cancel`
Only when status is "downloaded", "transferred" or "error".
Fields: `payment_id`
