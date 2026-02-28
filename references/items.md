# Items and Products

Base URL: `https://api.bexio.com`

Product/article catalog, stock locations, and stock areas (warehouses).

## Items

### Fetch a list of items
`GET /2.0/article`
Fields: `order_by`, `limit`, `offset`
### Create item
`POST /2.0/article`
Fields: `user_id`, `article_type_id`, `contact_id`, `deliverer_code`, `deliverer_name`, `deliverer_description`, `intern_code`, `intern_name`, `intern_description`, `purchase_price`, `sale_price`, `purchase_total`, `sale_total`, `currency_id`, `tax_income_id`, `tax_expense_id`, `unit_id`, `is_stock`, `stock_id`, `stock_place_id`, `stock_nr`, `stock_min_nr`, `width`, `height`, `weight`, `volume`, `html_text`, `remarks`, `delivery_price`, `article_group_id`, `account_id`, `expense_account_id`
### Search items
`POST /2.0/article/search`
Fields: `order_by`, `limit`, `offset`, `field`, `value`, `criteria`
### Fetch an item
`GET /2.0/article/{article_id}`
Fields: `article_id`
### Edit an item
`POST /2.0/article/{article_id}`
Fields: `article_id`, `user_id`, `contact_id`, `deliverer_code`, `deliverer_name`, `deliverer_description`, `intern_code`, `intern_name`, `intern_description`, `purchase_price`, `sale_price`, `purchase_total`, `sale_total`, `currency_id`, `tax_income_id`, `tax_expense_id`, `unit_id`, `is_stock`, `stock_id`, `stock_place_id`, `stock_nr`, `stock_min_nr`, `width`, `height`, `weight`, `volume`, `html_text`, `remarks`, `delivery_price`, `article_group_id`, `account_id`, `expense_account_id`
### Delete an item
`DELETE /2.0/article/{article_id}`
Fields: `article_id`

## Stock locations

### Fetch a list of stock locations
`GET /2.0/stock`
Fields: `order_by`, `limit`, `offset`
### Search stock locations
`POST /2.0/stock/search`
Fields: `order_by`, `limit`, `offset`, `field`, `value`, `criteria`

## Stock Areas

### Fetch a list of stock areas
`GET /2.0/stock_place`
Fields: `order_by`, `limit`, `offset`
### Search stock areas
`POST /2.0/stock_place/search`
Fields: `order_by`, `limit`, `offset`, `field`, `value`, `criteria`
