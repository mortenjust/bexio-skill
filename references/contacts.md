# Contacts

Base URL: `https://api.bexio.com`

Contact management: companies and people, relations between contacts, groups, sectors, additional addresses, salutations, and titles.

## Contacts

### Fetch a list of contacts
`GET /2.0/contact`
Fields: `order_by`, `limit`, `offset`, `show_archived`
### Create contact
`POST /2.0/contact`
Fields: `nr`, `contact_type_id`, `name_1`, `name_2`, `salutation_id`, `salutation_form`, `title_id`, `birthday`, `street_name`, `house_number`, `address_addition`, `postcode`, `city`, `country_id`, `mail`, `mail_second`, `phone_fixed`, `phone_fixed_second`, `phone_mobile`, `fax`, `url`, `skype_name`, `remarks`, `language_id`, `contact_group_ids`, `contact_branch_ids`, `user_id`, `owner_id`
### Search contacts
`POST /2.0/contact/search`
Fields: `order_by`, `limit`, `offset`, `show_archived`, `field`, `value`, `criteria`
### Fetch a contact
`GET /2.0/contact/{contact_id}`
Fields: `contact_id`, `show_archived`
### Edit a contact
`POST /2.0/contact/{contact_id}`
Fields: `contact_id`, `nr`, `contact_type_id`, `name_1`, `name_2`, `salutation_id`, `salutation_form`, `title_id`, `birthday`, `street_name`, `house_number`, `address_addition`, `postcode`, `city`, `country_id`, `mail`, `mail_second`, `phone_fixed`, `phone_fixed_second`, `phone_mobile`, `fax`, `url`, `skype_name`, `remarks`, `language_id`, `contact_group_ids`, `contact_branch_ids`, `user_id`, `owner_id`
### Delete a contact
`DELETE /2.0/contact/{contact_id}`
Contact is marked as deleted but can still be accessed via "show deleted contacts" filter.
Fields: `contact_id`
### Bulk create contacts
`POST /2.0/contact/_bulk_create`
Fields: `nr`, `contact_type_id`, `name_1`, `name_2`, `salutation_id`, `salutation_form`, `title_id`, `birthday`, `street_name`, `house_number`, `address_addition`, `postcode`, `city`, `country_id`, `mail`, `mail_second`, `phone_fixed`, `phone_fixed_second`, `phone_mobile`, `fax`, `url`, `skype_name`, `remarks`, `language_id`, `contact_group_ids`, `contact_branch_ids`, `user_id`, `owner_id`
### Restore a contact
`PATCH /2.0/contact/{contact_id}/restore`
Restores an archived contact.
Fields: `contact_id`

## Contact Relations

### Fetch a list of contact relations
`GET /2.0/contact_relation`
Fields: `order_by`, `limit`, `offset`
### Create contact relation
`POST /2.0/contact_relation`
Fields: `contact_id`, `contact_sub_id`, `description`
### Search contact relations
`POST /2.0/contact_relation/search`
Fields: `order_by`, `limit`, `offset`, `field`, `value`, `criteria`
### Fetch a contact relation
`GET /2.0/contact_relation/{contact_relation_id}`
Fields: `contact_relation_id`
### Edit a contact relation
`POST /2.0/contact_relation/{contact_relation_id}`
Fields: `contact_relation_id`, `contact_id`, `contact_sub_id`, `description`
### Delete a contact relation
`DELETE /2.0/contact_relation/{contact_relation_id}`
Fields: `contact_relation_id`

## Contact Groups

### Fetch a list of contact groups
`GET /2.0/contact_group`
Fields: `order_by`, `limit`, `offset`
### Create contact group
`POST /2.0/contact_group`
Fields: `name`
### Search contact groups
`POST /2.0/contact_group/search`
Fields: `order_by`, `limit`, `offset`, `field`, `value`, `criteria`
### Fetch a contact group
`GET /2.0/contact_group/{contact_group_id}`
Fields: `contact_group_id`
### Edit a contact group
`POST /2.0/contact_group/{contact_group_id}`
Fields: `contact_group_id`, `name`
### Delete a contact group
`DELETE /2.0/contact_group/{contact_group_id}`
Fields: `contact_group_id`

## Contact Sectors

### Fetch a list of contact sectors
`GET /2.0/contact_branch`
Fields: `order_by`, `limit`, `offset`
### Search contact sectors
`POST /2.0/contact_branch/search`
Fields: `order_by`, `limit`, `offset`, `field`, `value`, `criteria`

## Additional Addresses

### Fetch a list of additional addresses
`GET /2.0/contact/{contact_id}/additional_address`
Fields: `contact_id`, `order_by`, `limit`, `offset`
### Create additional address
`POST /2.0/contact/{contact_id}/additional_address`
Fields: `contact_id`, `name`, `name_addition`, `street_name`, `house_number`, `address_addition`, `postcode`, `city`, `country_id`, `subject`, `description`
### Search additional addresses
`POST /2.0/contact/{contact_id}/additional_address/search`
Fields: `contact_id`, `order_by`, `limit`, `offset`, `field`, `value`, `criteria`
### Fetch an additional address
`GET /2.0/contact/{contact_id}/additional_address/{additional_address_id}`
Fields: `contact_id`, `additional_address_id`
### Edit an additional address
`POST /2.0/contact/{contact_id}/additional_address/{additional_address_id}`
Fields: `contact_id`, `additional_address_id`, `name`, `name_addition`, `street_name`, `house_number`, `address_addition`, `postcode`, `city`, `country_id`, `subject`, `description`
### Delete an additional address
`DELETE /2.0/contact/{contact_id}/additional_address/{additional_address_id}`
Fields: `contact_id`, `additional_address_id`

## Salutations

### Fetch a list of salutations
`GET /2.0/salutation`
Fields: `limit`, `offset`
### Create salutation
`POST /2.0/salutation`
Fields: `name`
### Search salutations
`POST /2.0/salutation/search`
Fields: `limit`, `offset`, `field`, `value`, `criteria`
### Fetch a salutation
`GET /2.0/salutation/{salutation_id}`
Fields: `salutation_id`
### Edit a salutation
`POST /2.0/salutation/{salutation_id}`
Fields: `salutation_id`, `name`
### Delete a salutation
`DELETE /2.0/salutation/{salutation_id}`
Fields: `salutation_id`

## Titles

### Fetch a list of titles
`GET /2.0/title`
Fields: `order_by`, `limit`, `offset`
### Create title
`POST /2.0/title`
Fields: `name`
### Search titles
`POST /2.0/title/search`
Fields: `order_by`, `limit`, `offset`, `field`, `value`, `criteria`
### Fetch a title
`GET /2.0/title/{title_id}`
Fields: `title_id`
### Edit a title
`POST /2.0/title/{title_id}`
Fields: `title_id`, `name`
### Delete a title
`DELETE /2.0/title/{title_id}`
Fields: `title_id`
