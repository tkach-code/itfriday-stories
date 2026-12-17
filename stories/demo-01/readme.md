# ToDo App API

## Description

Develop a web api for ToDo app, make application design for backend part, collaborate in the team.
Repo <https://github.com/tkach-code/RefTodoApi>

### Steps

Go with slides using Excalidraw
stories\demo-01\TodoWebAPI-Demo.excalidraw 

#### Step 1

Project discussion. ToDo application. Save data in the database, display data on the web page.

Two developers in the team, one frontend, other backend. How to communicate and collaborate.

#### Step 2

High level application design and components: Frontend, Backend, Database.
Set of questions we ask.
Postpone all.
Concentrate on problem solving.

#### Step 3

Agree on OpenAPI specification document. Source control it. Display in SwaggerUI.

Develop specification in VSCode, display in Swagger, use code generation tools to make mock apis.

Demo: <http://localhost:8000/docs>

#### Step 4

Choose database.
Develop database.
Docker for everything.
Postgres, todo_items table. Schema and data delivered by infra.

``` bash
make db-up
make db-reset
```

#### Step 5

Gateway:
- Single entry point to API 
- API routing
- API version control
- Authentication
- Requests correlation
- Request logging
- Rate limiting

Different GW options, Kong. File based config.

#### Step 6

Web APIs

| Backend | Language | Web framework | Database access |
| --- | --- | --- | --- |
| dotnet | C# (.NET 11) | ASP.NET Core Minimal APIs | Entity Framework Core |
| node | TypeScript (Node 26) | Fastify | Kysely (query builder) |
| go | Go 1.27 | standard library | sqlc (SQL compiled into Go code) |
| rust | Rust | axum | sqlx (SQL checked at compile time) |

All connected to the same database.
All implement same Open API spec.
All use Clean Code practices for application design. 3 separate models: request/response DTO, domain entity, database row.
Multy level validation: DTO with json, Domain model with rules.
No code reuse between backends.
URS's for Todo app

#### Step 7

APIs demo
- Node, folders, tests in folders
- Dotnet, projects, tests separate in projects
- Go, packages, tests with packages in same folders
- Rust, modules, tests with same code files

#### Step 8

APIs tests.

``` bash
make test-smoke
```

Http tests in VSCode

#### Step 9

Results:
- Go and Rust images are 10-20 times smaller
- Node does not need build steps

Dotnet:
- All included: routing, OpenAPI, validation, logging, DI.
- Early error checks
- Good architecture maps naturally
- More ceremony

Node:
- Fast start
- No build steps
- Type check on runtime
- Largest image

Go:
- No magic, all included into standard lib
- Good with SQL
- Verbose code for errors

Rust:
- Types and owning
- Fast and small
- Slow first build
- Tight with DB on build time


In general some ceremony to make them behave the same
- Timestamp format
- Work with unicode
- Json NULL handling
- Same error messages
