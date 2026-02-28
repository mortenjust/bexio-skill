# Document Positions & Settings

Base URL: `https://api.bexio.com`

Line items and position types for sales documents (quotes, orders, invoices). Includes default, item, text, subtotal, discount, pagebreak, and sub positions, plus document settings and templates.

The `{kb_document_type}` path parameter accepts: `kb_offer` (quotes), `kb_order` (orders), `kb_invoice` (invoices).

## Document Settings

### Fetch a list of document settings
`GET /2.0/kb_item_setting`
Fields: `order_by`

## Comments

### Fetch a list of comments
`GET /2.0/{kb_document_type}/{document_id}/comment`
Fields: `kb_document_type`, `document_id`, `limit`, `offset`
### Create a comment
`POST /2.0/{kb_document_type}/{document_id}/comment`
Fields: `kb_document_type`, `document_id`, `text`, `user_id`, `user_email`, `user_name`, `is_public`
### Fetch a comment
`GET /2.0/{kb_document_type}/{document_id}/comment/{comment_id}`
Fields: `kb_document_type`, `document_id`, `comment_id`

## Default positions

### Fetch a list of default positions
`GET /2.0/{kb_document_type}/{document_id}/kb_position_custom`
Fields: `kb_document_type`, `document_id`, `limit`, `offset`
### Create a default position
`POST /2.0/{kb_document_type}/{document_id}/kb_position_custom`
Fields: `kb_document_type`, `document_id`, `amount`, `amount_reserved`, `amount_open`, `amount_completed`, `unit_id`, `account_id`, `tax_id`, `text`, `unit_price`, `discount_in_percent`, `is_optional`
### Fetch a default position
`GET /2.0/{kb_document_type}/{document_id}/kb_position_custom/{position_id}`
Fields: `kb_document_type`, `document_id`, `position_id`
### Edit a default position
`POST /2.0/{kb_document_type}/{document_id}/kb_position_custom/{position_id}`
Fields: `kb_document_type`, `document_id`, `position_id`, `amount`, `amount_reserved`, `amount_open`, `amount_completed`, `unit_id`, `account_id`, `tax_id`, `text`, `unit_price`, `discount_in_percent`, `is_optional`
### Delete a default position
`DELETE /2.0/{kb_document_type}/{document_id}/kb_position_custom/{position_id}`
Fields: `kb_document_type`, `document_id`, `position_id`

## Item positions

### Fetch a list of item positions
`GET /2.0/{kb_document_type}/{document_id}/kb_position_article`
Fields: `kb_document_type`, `document_id`, `limit`, `offset`
### Create an item position
`POST /2.0/{kb_document_type}/{document_id}/kb_position_article`
Fields: `kb_document_type`, `document_id`, `amount`, `amount_reserved`, `amount_open`, `amount_completed`, `unit_id`, `account_id`, `tax_id`, `text`, `unit_price`, `discount_in_percent`, `is_optional`, `article_id`
### Fetch an item position
`GET /2.0/{kb_document_type}/{document_id}/kb_position_article/{position_id}`
Fields: `kb_document_type`, `document_id`, `position_id`
### Edit an item position
`POST /2.0/{kb_document_type}/{document_id}/kb_position_article/{position_id}`
Fields: `kb_document_type`, `document_id`, `position_id`, `amount`, `amount_reserved`, `amount_open`, `amount_completed`, `unit_id`, `account_id`, `tax_id`, `text`, `unit_price`, `discount_in_percent`, `is_optional`, `article_id`
### Delete a item position
`DELETE /2.0/{kb_document_type}/{document_id}/kb_position_article/{position_id}`
Fields: `kb_document_type`, `document_id`, `position_id`

## Text positions

### Fetch a list of text positions
`GET /2.0/{kb_document_type}/{document_id}/kb_position_text`
Fields: `kb_document_type`, `document_id`, `limit`, `offset`
### Create a text position
`POST /2.0/{kb_document_type}/{document_id}/kb_position_text`
Fields: `kb_document_type`, `document_id`, `text`, `show_pos_nr`
### Fetch a text position
`GET /2.0/{kb_document_type}/{document_id}/kb_position_text/{position_id}`
Fields: `kb_document_type`, `document_id`, `position_id`
### Edit a text position
`POST /2.0/{kb_document_type}/{document_id}/kb_position_text/{position_id}`
Fields: `kb_document_type`, `document_id`, `position_id`, `text`, `show_pos_nr`
### Delete a text position
`DELETE /2.0/{kb_document_type}/{document_id}/kb_position_text/{position_id}`
Fields: `kb_document_type`, `document_id`, `position_id`

## Subtotal positions

### Fetch a list of subtotal positions
`GET /2.0/{kb_document_type}/{document_id}/kb_position_subtotal`
Fields: `kb_document_type`, `document_id`, `limit`, `offset`
### Create a subtotal position
`POST /2.0/{kb_document_type}/{document_id}/kb_position_subtotal`
Fields: `kb_document_type`, `document_id`, `text`
### Fetch a subtotal position
`GET /2.0/{kb_document_type}/{document_id}/kb_position_subtotal/{position_id}`
Fields: `kb_document_type`, `document_id`, `position_id`
### Edit a subtotal position
`POST /2.0/{kb_document_type}/{document_id}/kb_position_subtotal/{position_id}`
Fields: `kb_document_type`, `document_id`, `position_id`, `text`
### Delete a subtotal position
`DELETE /2.0/{kb_document_type}/{document_id}/kb_position_subtotal/{position_id}`
Fields: `kb_document_type`, `document_id`, `position_id`

## Discount positions

### Fetch a list of discount positions
`GET /2.0/{kb_document_type}/{document_id}/kb_position_discount`
Fields: `kb_document_type`, `document_id`, `limit`, `offset`
### Create a discount position
`POST /2.0/{kb_document_type}/{document_id}/kb_position_discount`
Fields: `kb_document_type`, `document_id`, `text`, `is_percentual`, `value`
### Fetch a discount position
`GET /2.0/{kb_document_type}/{document_id}/kb_position_discount/{position_id}`
Fields: `kb_document_type`, `document_id`, `position_id`
### Edit a discount position
`POST /2.0/{kb_document_type}/{document_id}/kb_position_discount/{position_id}`
Fields: `kb_document_type`, `document_id`, `position_id`, `text`, `is_percentual`, `value`
### Delete a discount position
`DELETE /2.0/{kb_document_type}/{document_id}/kb_position_discount/{position_id}`
Fields: `kb_document_type`, `document_id`, `position_id`

## Pagebreak positions

### Fetch a list of pagebreak positions
`GET /2.0/{kb_document_type}/{document_id}/kb_position_pagebreak`
Fields: `kb_document_type`, `document_id`, `limit`, `offset`
### Create a pagebreak position
`POST /2.0/{kb_document_type}/{document_id}/kb_position_pagebreak`
Fields: `kb_document_type`, `document_id`, `pagebreak`
### Fetch a pagebreak position
`GET /2.0/{kb_document_type}/{document_id}/kb_position_pagebreak/{position_id}`
Fields: `kb_document_type`, `document_id`, `position_id`
### Edit a pagebreak position
`POST /2.0/{kb_document_type}/{document_id}/kb_position_pagebreak/{position_id}`
Fields: `kb_document_type`, `document_id`, `position_id`, `pagebreak`
### Delete a pagebreak position
`DELETE /2.0/{kb_document_type}/{document_id}/kb_position_pagebreak/{position_id}`
Fields: `kb_document_type`, `document_id`, `position_id`

## Sub positions

### Fetch a list of sub positions
`GET /2.0/{kb_document_type}/{document_id}/kb_position_subposition`
Fields: `kb_document_type`, `document_id`, `limit`, `offset`
### Create a sub position
`POST /2.0/{kb_document_type}/{document_id}/kb_position_subposition`
Fields: `kb_document_type`, `document_id`, `text`, `show_pos_nr`
### Fetch a sub position
`GET /2.0/{kb_document_type}/{document_id}/kb_position_subposition/{position_id}`
Fields: `kb_document_type`, `document_id`, `position_id`
### Edit a sub position
`POST /2.0/{kb_document_type}/{document_id}/kb_position_subposition/{position_id}`
Fields: `kb_document_type`, `document_id`, `position_id`, `text`, `show_pos_nr`
### Delete a sub position
`DELETE /2.0/{kb_document_type}/{document_id}/kb_position_subposition/{position_id}`
Fields: `kb_document_type`, `document_id`, `position_id`

## Document templates

### List document templates
`GET /3.0/document_templates`
