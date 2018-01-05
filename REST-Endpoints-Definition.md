# REST Endpoints exposed by The System
The system exposes three REST endpoints for basic CRUD operations for these entities: **User**, **Ticket**, **Project**.

## User Endpoint
`GET /users`

returns JSON array representing all users stored in the system. The result will have the following format:
```
{
  "id":1,
  "username":"nikitatroshenko",
  "role":"DEVELOPER"
}
```

`GET /users/{id}`

returns JSON object with information about user identified by `{id}`

`POST /users`

creates a new user in the system. Expects JSON with user data in request body. `"role"` may be `{"DEVELOPER"|"MANAGER"}`. Created user's details can be found at url provided in response `location` header.

`PUT /users/{id}`

updates user with information provided in request body. Information is expected to be a JSON object.

`DELETE /users/{id}`

deletes user identified by `{id}`

## Project Endpoint

`GET /projects`

returns a JSON array of project objects in the system. A project object will have the following format:
```
{
  "id":1,
  "projectKey":"PNDPROJ",
  "manager":{
    "id":1,
    "username":"nikitatroshenko",
    "role":"MANAGER"
  }
}
```

`GET /projects/{id}`

`POST /{username}/projects`

Create a new **Project** managed by user with username=`{username}`. The `manager` field in request body JSON is ignored.

`PUT /projects/{id}`

`DELETE /projects/{id}`

## Ticket Endpoint

`GET /tickets`

`GET /tickets/{id}`

The ticket JSON has the following format:
```
{
  "id": 2,
  "ticketKey": "PNDPROJ-001",
  "project": {
    "id": 1,
    "manager": {
      "id": 2,
      "username": "nikitatroshenko",
      "role": "MANAGER"
    },
    "projectKey": "PNDPROJ",
    "description": "A sample project for Panda Project Management System"
  },
  "assignee": {
    "id": 1,
    "username": "anassignee",
    "role": "DEVELOPER"
  },
  "name": "First Ticket",
  "dueDate": null,
  "ticketStatus": 0,
  "ticketType": 0,
  "description": "A very first ticket"
}
```

`POST /{username}/{projectKey}/tickets`

Creates a new ticket under project identified by `{projectKey}` and reporter identified by their `{username}`. It is not supported for now to create a ticket with specified `assignee` field. Use `PUT` method to update this field. The field `project` is ignored while creation since project is defined by path variable.

`PUT /tickets/{id}`

`DELETE /tickets/{id}`