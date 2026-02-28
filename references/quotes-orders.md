# Quotes, Orders & Deliveries

Base URL: `https://api.bexio.com`

Sales quotes (offers), orders, and deliveries -- lifecycle management, PDF generation, email sending, and conversions between document types.

## Quotes

### Fetch a list of quotes
`GET /2.0/kb_offer`
Fields: `order_by`, `limit`, `offset`
### Create quote
`POST /2.0/kb_offer`
Fields: `document_nr`, `title`, `contact_id`, `contact_sub_id`, `user_id`, `pr_project_id`, `logopaper_id`, `language_id`, `bank_account_id`, `currency_id`, `payment_type_id`, `header`, `footer`, `mwst_type`, `mwst_is_net`, `show_position_taxes`, `is_valid_from`, `is_valid_until`, `contact_address_manual`, `delivery_address_type`, `delivery_address_manual`, `api_reference`, `viewed_by_client_at`, `kb_terms_of_payment_template_id`, `template_slug`, `positions`
### Search quotes
`POST /2.0/kb_offer/search`
Fields: `order_by`, `limit`, `offset`, `field`, `value`, `criteria`
### Fetch a quote
`GET /2.0/kb_offer/{quote_id}`
Fields: `quote_id`
### Edit a quote
`POST /2.0/kb_offer/{quote_id}`
Fields: `quote_id`, `document_nr`, `title`, `contact_id`, `contact_sub_id`, `user_id`, `pr_project_id`, `logopaper_id`, `language_id`, `bank_account_id`, `currency_id`, `payment_type_id`, `header`, `footer`, `mwst_type`, `mwst_is_net`, `show_position_taxes`, `is_valid_from`, `is_valid_until`, `contact_address_manual`, `delivery_address_type`, `delivery_address_manual`, `api_reference`, `viewed_by_client_at`, `kb_terms_of_payment_template_id`, `template_slug`
### Delete a quote
`DELETE /2.0/kb_offer/{quote_id}`
Fields: `quote_id`
### Issue a quote
`POST /2.0/kb_offer/{quote_id}/issue`
Quote must be in draft status.
Fields: `quote_id`
### Revert issue a quote
`POST /2.0/kb_offer/{quote_id}/revertIssue`
Reverts quote to draft status.
Fields: `quote_id`
### Accept a quote
`POST /2.0/kb_offer/{quote_id}/accept`
Fields: `quote_id`
### Decline a quote
`POST /2.0/kb_offer/{quote_id}/reject`
Fields: `quote_id`
### Reissue a quote
`POST /2.0/kb_offer/{quote_id}/reissue`
Changes status to pending from either accepted or declined.
Fields: `quote_id`
### Mark quote as sent
`POST /2.0/kb_offer/{quote_id}/mark_as_sent`
Fields: `quote_id`
### Show PDF
`GET /2.0/kb_offer/{quote_id}/pdf`
Fields: `quote_id`, `logopaper`
### Send a quote
`POST /2.0/kb_offer/{quote_id}/send`
Sends quote by email.
Fields: `quote_id`, `recipient_email`, `subject`, `message`, `mark_as_open`, `attach_pdf`
### Copy a quote
`POST /2.0/kb_offer/{quote_id}/copy`
Fields: `quote_id`, `contact_id`, `contact_sub_id`, `is_valid_from`, `pr_project_id`, `title`
### Create order from quote
`POST /2.0/kb_offer/{quote_id}/order`
Fields: `quote_id`, `positions`
### Create invoice from quote
`POST /2.0/kb_offer/{quote_id}/invoice`
Fields: `quote_id`, `positions`

## Orders

### Fetch a list of orders
`GET /2.0/kb_order`
Fields: `order_by`, `limit`, `offset`
### Create order
`POST /2.0/kb_order`
Fields: `document_nr`, `title`, `contact_id`, `contact_sub_id`, `user_id`, `pr_project_id`, `logopaper_id`, `language_id`, `bank_account_id`, `currency_id`, `payment_type_id`, `header`, `footer`, `mwst_type`, `mwst_is_net`, `show_position_taxes`, `is_valid_from`, `contact_address_manual`, `delivery_address_type`, `delivery_address_manual`, `api_reference`, `template_slug`, `positions`
### Search orders
`POST /2.0/kb_order/search`
Fields: `order_by`, `limit`, `offset`, `field`, `value`, `criteria`
### Fetch an order
`GET /2.0/kb_order/{order_id}`
Fields: `order_id`
### Edit an order
`POST /2.0/kb_order/{order_id}`
Fields: `order_id`, `document_nr`, `title`, `contact_id`, `contact_sub_id`, `user_id`, `pr_project_id`, `logopaper_id`, `language_id`, `bank_account_id`, `currency_id`, `payment_type_id`, `header`, `footer`, `mwst_type`, `mwst_is_net`, `show_position_taxes`, `is_valid_from`, `contact_address_manual`, `delivery_address_type`, `delivery_address_manual`, `api_reference`, `template_slug`
### Delete an order
`DELETE /2.0/kb_order/{order_id}`
Fields: `order_id`
### Create delivery from order
`POST /2.0/kb_order/{order_id}/delivery`
Fields: `order_id`, `positions`
### Create invoice from order
`POST /2.0/kb_order/{order_id}/invoice`
Fields: `order_id`, `positions`
### Show PDF
`GET /2.0/kb_order/{order_id}/pdf`
Fields: `order_id`, `logopaper`
### Show repetition
`GET /2.0/kb_order/{order_id}/repetition`
Fields: `order_id`
### Edit a repetition
`POST /2.0/kb_order/{order_id}/repetition`
Fields: `order_id`, `start`, `end`, `repetition`
### Delete a repetition
`DELETE /2.0/kb_order/{order_id}/repetition`
Fields: `order_id`

## Deliveries

### Fetch a list of deliveries
`GET /2.0/kb_delivery`
Fields: `order_by`, `limit`, `offset`
### Fetch a delivery
`GET /2.0/kb_delivery/{delivery_id}`
Fields: `delivery_id`
### Issue a delivery
`POST /2.0/kb_delivery/{delivery_id}/issue`
Delivery must be in draft status.
Fields: `delivery_id`
