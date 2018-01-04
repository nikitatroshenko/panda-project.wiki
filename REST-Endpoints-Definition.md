# REST Endpoints exposed by The System
The system exposes three REST endpoints for basic CRUD operations for these entities: **User**, **Ticket**, **Project**.

## User Endpoint
`GET /users`

returns JSON array representing all users stored in the system

`GET /users/{id}`

returns JSON object with information about user identified by `{id}`

`POST /users`

creates a new user in the system. Created user's details can be found at url provided in response JSON property `"url"`.

`PUT /users/{id}`

updates user with information provided in query parameter `user`. Information is expected to be a JSON object.

`DELETE /users/{id}`

deletes user identified by `{id}`

## Project Endpoint

`GET /projects`

`GET /projects/{id}`

`POST /{username}/projects`

Create a new **Project** managed by user with username=`{username}`.

`PUT /projects/{id}`

`DELETE /projects/{id}`

## Ticket Endpoint

`GET /tickets`

`GET /tickets/{id}`

`POST /{projectKey}/tickets`

Creates a new ticket under project identified by `{projectKey}`

`PUT /tickets/{id}`

`DELETE /tickets/{id}`