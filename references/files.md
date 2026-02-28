# Files

Base URL: `https://api.bexio.com`

File upload, download, search, preview, and usage tracking for documents attached to a bexio company.

## Files

### Fetch a list of files
`GET /3.0/files`
Fields: `archived_state`, `offset`, `order_by`
### Create new file
`POST /3.0/files`
Fields: `file`
### Search files
`POST /3.0/files/search`
Filter archived files via `archived_state` (all, archived, not_archived).
Fields: `archived_state`, `limit`, `offset`, `field`, `value`, `criteria`
### Get single file
`GET /3.0/files/{file_id}`
Fields: `file_id`
### Delete a existing file
`DELETE /3.0/files/{file_id}`
Sets file state to deleted. Cannot be undone.
Fields: `file_id`
### Update existing file
`PATCH /3.0/files/{file_id}`
Fields: `file_id`, `name`, `is_archived`, `source_type`
### Download file
`GET /3.0/files/{file_id}/download`
Returns file content as stream.
Fields: `file_id`
### Get file preview
`GET /3.0/files/{file_id}/preview`
Returns preview image as stream.
Fields: `file_id`
### Show file usage
`GET /3.0/files/{file_id}/usage`
Fields: `file_id`
