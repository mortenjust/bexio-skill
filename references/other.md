# Other endpoints

Base URL: `https://api.bexio.com`

Company profile, country/language lookups, notes, payment types, permissions, tasks, units, and user management.

## Company Profile

### Fetch a list of company profiles
`GET /2.0/company_profile`
Each account currently has only one company profile.
### Show company profile
`GET /2.0/company_profile/{profile_id}`
Fields: `profile_id`

## Countries

### Fetch a list of countries
`GET /2.0/country`
Fields: `order_by`, `limit`, `offset`
### Create country
`POST /2.0/country`
Fields: `name`, `name_short`, `iso3166_alpha2`
### Search countries
`POST /2.0/country/search`
Fields: `order_by`, `limit`, `offset`, `field`, `value`, `criteria`
### Fetch a country
`GET /2.0/country/{country_id}`
Fields: `country_id`
### Edit a country
`POST /2.0/country/{country_id}`
Fields: `country_id`, `name`, `name_short`, `iso3166_alpha2`
### Delete a country
`DELETE /2.0/country/{country_id}`
Fields: `country_id`

## Languages

### Fetch a list of languages
`GET /2.0/language`
Fields: `order_by`, `limit`, `offset`
### Search languages
`POST /2.0/language/search`
Fields: `order_by`, `limit`, `offset`, `field`, `value`, `criteria`

## Notes

### Fetch a list of notes
`GET /2.0/note`
Fields: `limit`, `offset`
### Create note
`POST /2.0/note`
Fields: `user_id`, `event_start`, `subject`, `info`, `contact_id`, `pr_project_id`, `entry_id`, `module_id`
### Search notes
`POST /2.0/note/search`
Fields: `limit`, `offset`, `field`, `value`, `criteria`
### Fetch a note
`GET /2.0/note/{note_id}`
Fields: `note_id`
### Edit a note
`POST /2.0/note/{note_id}`
Fields: `note_id`, `user_id`, `event_start`, `subject`, `info`, `contact_id`, `pr_project_id`, `entry_id`, `module_id`
### Delete a note
`DELETE /2.0/note/{note_id}`
Fields: `note_id`

## Payment Types

### Fetch a list of payment types
`GET /2.0/payment_type`
Fields: `order_by`, `limit`, `offset`
### Search payment types
`POST /2.0/payment_type/search`
Fields: `order_by`, `limit`, `offset`, `field`, `value`, `criteria`

## Permissions

### Get access information of logged in user
`GET /3.0/permissions`
Returns components and user permissions.

## Tasks

### Fetch a list of tasks
`GET /2.0/task`
Fields: `order_by`, `limit`, `offset`
### Create task
`POST /2.0/task`
Fields: `user_id`, `finish_date`, `subject`, `info`, `contact_id`, `sub_contact_id`, `pr_project_id`, `entry_id`, `module_id`, `todo_status_id`, `todo_priority_id`, `have_remember`, `remember_type_id`, `remember_time_id`, `communication_kind_id`
### Search tasks
`POST /2.0/task/search`
Fields: `order_by`, `limit`, `offset`, `field`, `value`, `criteria`
### Fetch a task
`GET /2.0/task/{task_id}`
Fields: `task_id`
### Edit a task
`POST /2.0/task/{task_id}`
Fields: `task_id`, `user_id`, `finish_date`, `subject`, `info`, `contact_id`, `sub_contact_id`, `pr_project_id`, `entry_id`, `module_id`, `todo_status_id`, `todo_priority_id`, `have_remember`, `remember_type_id`, `remember_time_id`, `communication_kind_id`
### Delete a task
`DELETE /2.0/task/{task_id}`
Fields: `task_id`
### Task priorities
`GET /2.0/todo_priority`
Fields: `order_by`, `limit`, `offset`
### Task status
`GET /2.0/todo_status`
Fields: `order_by`, `limit`, `offset`

## Units

### Fetch a list of units
`GET /2.0/unit`
Fields: `limit`, `offset`
### Create unit
`POST /2.0/unit`
Fields: `name`
### Search units
`POST /2.0/unit/search`
Fields: `limit`, `offset`, `field`, `value`, `criteria`
### Fetch a unit
`GET /2.0/unit/{unit_id}`
Fields: `unit_id`
### Edit a unit
`POST /2.0/unit/{unit_id}`
Fields: `unit_id`, `name`
### Delete a unit
`DELETE /2.0/unit/{unit_id}`
Fields: `unit_id`

## User Management

### Fetch a list of users
`GET /3.0/users`
Fields: `limit`, `offset`
### Fetch a user
`GET /3.0/users/{user_id}`
Fields: `user_id`
### Fetch the authenticated user
`GET /3.0/users/me`
Returns the user authenticated by the bearer token.
### Fetch a list of fictional users
`GET /3.0/fictional_users`
Fictional users can be used in dropdowns but cannot log in.
Fields: `limit`, `offset`
### Create a fictional user
`POST /3.0/fictional_users`
Fields: `salutation_type`, `firstname`, `lastname`, `email`, `title_id`
### Fetch a fictional User
`GET /3.0/fictional_users/{fictional_user_id}`
Fields: `fictional_user_id`
### Delete a fictional user
`DELETE /3.0/fictional_users/{fictional_user_id}`
Fields: `fictional_user_id`
### Update a fictional User
`PATCH /3.0/fictional_users/{fictional_user_id}`
Fields: `fictional_user_id`, `salutation_type`, `firstname`, `lastname`, `email`, `title_id`
