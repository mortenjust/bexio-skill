# Purchase

Base URL: `https://api.bexio.com`

Bills (vendor invoices), expenses, purchase orders, and outgoing payments.

## Bills

### Get Bills
`GET /4.0/purchase/bills`
Fields: `limit`, `page`, `order`, `sort`, `search_term`, `fields[]`, `status`, `bill_date_start`, `bill_date_end`, `due_date_start`, `due_date_end`, `vendor_ref`, `title`, `currency_code`, `pending_amount_min`, `pending_amount_max`, `vendor`, `gross_min`, `gross_max`, `net_min`, `net_max`, `document_no`, `supplier_id`, `average_exchange_rate_enabled`
### Create new Bill
`POST /4.0/purchase/bills`
Fields: `supplier_id`, `vendor_ref`, `title`, `contact_partner_id`, `bill_date`, `due_date`, `amount_man`, `amount_calc`, `manual_amount`, `currency_code`, `exchange_rate`, `base_currency_amount`, `item_net`, `purchase_order_id`, `qr_bill_information`, `attachment_ids`, `address`, `line_items`, `discounts`, `payment`
### Get Bill
`GET /4.0/purchase/bills/{id}`
Fields: `id`
### Update Bill
`PUT /4.0/purchase/bills/{id}`
Fields: `id`, `document_no`, `title`, `supplier_id`, `vendor_ref`, `amount_man`, `amount_calc`, `manual_amount`, `contact_partner_id`, `bill_date`, `due_date`, `currency_code`, `exchange_rate`, `item_net`, `split_into_line_items`, `base_currency_amount`, `attachment_ids`, `address`, `line_items`, `discounts`, `payment`
### Delete Bill
`DELETE /4.0/purchase/bills/{id}`
Bill can only be removed when in status DRAFT.
Fields: `id`
### Update Bill status
`PUT /4.0/purchase/bills/{id}/bookings/{status}`
Fields: `id`, `status`
### Execute Bill action
`POST /4.0/purchase/bills/{id}/actions`
Fields: `id`, `action`
### Validate whether document number is available or not
`GET /4.0/purchase/documentnumbers/bills`
Fields: `document_no`

## Expenses

### Get Expenses
`GET /4.0/expenses`
Fields: `limit`, `page`, `order`, `sort`, `vendor`, `gross_min`, `gross_max`, `net_min`, `net_max`, `paid_on_start`, `paid_on_end`, `created_at_start`, `created_at_end`, `title`, `currency_code`, `document_no`, `supplier_id`, `project_id`
### Create new Expense
`POST /4.0/expenses`
Fields: `paid_on`, `currency_code`, `supplier_id`, `title`, `bank_account_id`, `booking_account_id`, `amount`, `tax_id`, `exchange_rate`, `base_currency_amount`, `attachment_ids`, `address`
### Get Expense
`GET /4.0/expenses/{id}`
Fields: `id`
### Update Expense
`PUT /4.0/expenses/{id}`
Fields: `id`, `paid_on`, `currency_code`, `exchange_rate`, `supplier_id`, `document_no`, `title`, `bank_account_id`, `booking_account_id`, `amount`, `tax_id`, `base_currency_amount`, `attachment_ids`, `address`
### Delete Expense
`DELETE /4.0/expenses/{id}`
Expense cannot be removed when status is DONE.
Fields: `id`
### Update Expense status
`PUT /4.0/expenses/{id}/bookings/{status}`
Fields: `id`, `status`
### Execute Expense action
`POST /4.0/expenses/{id}/actions`
Fields: `id`, `action`
### Validate whether document number is available or not
`GET /4.0/expenses/documentnumbers`
Fields: `document_no`

## Purchase Orders

### Fetch a list of purchase orders
`GET /3.0/purchase_orders`
Fields: `order_by`, `limit`, `offset`
### Create a purchase order
`POST /3.0/purchase_orders`
Fields: `id`, `document_nr`, `kb_payment_template_id`, `payment_type_id`, `title`, `contact_id`, `contact_sub_id`, `template_slug`, `user_id`, `project_id`, `logopaper_id`, `language`, `language_id`, `bank_account_id`, `currency`, `currency_id`, `header`, `footer`, `mwst_type`, `mwst_is_net`, `is_compact_view`, `show_position_taxes`, `salesman_user_id`, `is_valid_from`, `is_valid_to`, `delivery_address_type`, `contact_address_manual`, `delivery_address_manual`, `nb_decimals_amount`, `nb_decimals_price`, `terms_of_payment_text`, `reference`, `api_reference`, `mail`, `is_valid_until`, `created_at`, `updated_at`, `custom_translations`, `date_format`, `positions`
### Fetch a single purchase order
`GET /3.0/purchase_orders/{purchase_order_id}`
Fields: `purchase_order_id`
### Update a single purchase order
`PUT /3.0/purchase_orders/{purchase_order_id}`
Fields: `purchase_order_id`, `id`, `document_nr`, `kb_payment_template_id`, `payment_type_id`, `title`, `contact_id`, `contact_sub_id`, `template_slug`, `user_id`, `project_id`, `logopaper_id`, `language`, `language_id`, `bank_account_id`, `currency`, `currency_id`, `header`, `footer`, `mwst_type`, `mwst_is_net`, `is_compact_view`, `show_position_taxes`, `salesman_user_id`, `is_valid_from`, `is_valid_to`, `delivery_address_type`, `contact_address_manual`, `delivery_address_manual`, `nb_decimals_amount`, `nb_decimals_price`, `terms_of_payment_text`, `reference`, `api_reference`, `mail`, `is_valid_until`, `created_at`, `updated_at`, `custom_translations`, `date_format`
### Delete a purchase order
`DELETE /3.0/purchase_orders/{purchase_order_id}`
Fields: `purchase_order_id`

## Outgoing Payment

### Retrieve Outgoing Payments
`GET /4.0/purchase/outgoing-payments`
Fields: `bill_id`, `limit`, `page`, `order`, `sort`
### Edit Outgoing Payment
`PUT /4.0/purchase/outgoing-payments`
Fields: `payment_id`, `execution_date`, `amount`, `fee_type`, `is_salary_payment`, `reference_no`, `message`, `receiver_iban`, `receiver_name`, `receiver_street`, `receiver_house_no`, `receiver_city`, `receiver_postcode`, `receiver_country_code`
### Create new Outgoing Payment
`POST /4.0/purchase/outgoing-payments`
Fields: `bill_id`, `payment_type`, `execution_date`, `amount`, `currency_code`, `exchange_rate`, `note`, `sender_bank_account_id`, `sender_iban`, `sender_name`, `sender_street`, `sender_house_no`, `sender_city`, `sender_postcode`, `sender_country_code`, `sender_bc_no`, `sender_bank_no`, `sender_bank_name`, `receiver_account_no`, `receiver_iban`, `receiver_name`, `receiver_street`, `receiver_house_no`, `receiver_city`, `receiver_postcode`, `receiver_country_code`, `receiver_bc_no`, `receiver_bank_no`, `receiver_bank_name`, `fee_type`, `is_salary_payment`, `reference_no`, `message`, `booking_text`
### Get Outgoing Payment
`GET /4.0/purchase/outgoing-payments/{id}`
Fields: `id`
### Delete Outgoing Payment
`DELETE /4.0/purchase/outgoing-payments/{id}`
Cannot be removed when RECONCILED (transaction_id is not null) or when Business Year is Closed/Locked.
Fields: `id`
