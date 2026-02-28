# Projects and Time Tracking

Base URL: `https://api.bexio.com`

Project management with milestones and work packages, timesheets, business activities, and communication types.

## Projects

### Fetch a list of projects
`GET /2.0/pr_project`
Fields: `order_by`, `limit`, `offset`
### Create project
`POST /2.0/pr_project`
Fields: `document_nr`, `name`, `start_date`, `end_date`, `comment`, `pr_state_id`, `pr_project_type_id`, `contact_id`, `contact_sub_id`, `pr_invoice_type_id`, `pr_invoice_type_amount`, `pr_budget_type_id`, `pr_budget_type_amount`, `user_id`
### Search projects
`POST /2.0/pr_project/search`
Fields: `order_by`, `limit`, `offset`, `field`, `value`, `criteria`
### Fetch a project
`GET /2.0/pr_project/{project_id}`
Fields: `project_id`
### Edit a project
`POST /2.0/pr_project/{project_id}`
Fields: `project_id`, `document_nr`, `name`, `start_date`, `end_date`, `comment`, `pr_state_id`, `pr_project_type_id`, `contact_id`, `contact_sub_id`, `pr_invoice_type_id`, `pr_invoice_type_amount`, `pr_budget_type_id`, `pr_budget_type_amount`, `user_id`
### Delete a project
`DELETE /2.0/pr_project/{project_id}`
Fields: `project_id`
### Archive a project
`POST /2.0/pr_project/{project_id}/archive`
Fields: `project_id`
### Unarchive a project
`POST /2.0/pr_project/{project_id}/reactivate`
Fields: `project_id`
### Project status
`GET /2.0/pr_project_state`
Fetches all project status values.
### Project types
`GET /2.0/pr_project_type`
Fields: `order_by`
### Fetch a list of milestones
`GET /3.0/projects/{project_id}/milestones`
Fields: `project_id`, `limit`, `offset`
### Create milestone
`POST /3.0/projects/{project_id}/milestones`
Fields: `project_id`, `name`, `end_date`, `comment`, `pr_parent_milestone_id`
### Fetch a milestone
`GET /3.0/projects/{project_id}/milestones/{milestone_id}`
Fields: `project_id`, `milestone_id`
### Edit a milestone
`POST /3.0/projects/{project_id}/milestones/{milestone_id}`
Fields: `project_id`, `milestone_id`, `name`, `end_date`, `comment`, `pr_parent_milestone_id`
### Delete a milestone
`DELETE /3.0/projects/{project_id}/milestones/{milestone_id}`
Fields: `project_id`, `milestone_id`
### Fetch a list of work packages
`GET /3.0/projects/{project_id}/packages`
Fields: `project_id`, `limit`, `offset`
### Create work package
`POST /3.0/projects/{project_id}/packages`
Fields: `project_id`, `name`, `spent_time_in_hours`, `estimated_time_in_hours`, `comment`, `pr_milestone_id`
### Fetch a work package
`GET /3.0/projects/{project_id}/packages/{package_id}`
Fields: `project_id`, `package_id`
### Delete a work package
`DELETE /3.0/projects/{project_id}/packages/{package_id}`
Fields: `project_id`, `package_id`
### Edit a work package
`PATCH /3.0/projects/{project_id}/packages/{package_id}`
Fields: `project_id`, `package_id`, `name`, `spent_time_in_hours`, `estimated_time_in_hours`, `comment`, `pr_milestone_id`

## Timesheets

### Fetch a list of timesheets
`GET /2.0/timesheet`
Fields: `order_by`, `limit`, `offset`
### Create timesheet
`POST /2.0/timesheet`
Fields: `user_id`, `status_id`, `client_service_id`, `text`, `allowable_bill`, `charge`, `contact_id`, `sub_contact_id`, `pr_project_id`, `pr_package_id`, `pr_milestone_id`, `estimated_time`, `tracking`
### Search timesheets
`POST /2.0/timesheet/search`
Fields: `order_by`, `limit`, `offset`, `field`, `value`, `criteria`
### Fetch a timesheet
`GET /2.0/timesheet/{timesheet_id}`
Fields: `timesheet_id`
### Edit a timesheet
`POST /2.0/timesheet/{timesheet_id}`
Fields: `timesheet_id`, `user_id`, `status_id`, `client_service_id`, `text`, `allowable_bill`, `charge`, `contact_id`, `sub_contact_id`, `pr_project_id`, `pr_package_id`, `pr_milestone_id`, `estimated_time`, `tracking`
### Delete a timesheet
`DELETE /2.0/timesheet/{timesheet_id}`
Fields: `timesheet_id`
### Timesheet status
`GET /2.0/timesheet_status`
Fields: `order_by`, `limit`, `offset`

## Business Activities

### Fetch a list of business activities
`GET /2.0/client_service`
Fields: `order_by`, `limit`, `offset`
### Create business activity
`POST /2.0/client_service`
Fields: `name`, `default_is_billable`, `default_price_per_hour`, `account_id`
### Search business activities
`POST /2.0/client_service/search`
Fields: `order_by`, `limit`, `offset`, `field`, `value`, `criteria`

## Communication Types

### Fetch a list of communication types
`GET /2.0/communication_kind`
Fields: `order_by`, `limit`, `offset`
### Search communication types
`POST /2.0/communication_kind/search`
Fields: `order_by`, `limit`, `offset`, `field`, `value`, `criteria`
