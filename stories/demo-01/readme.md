# ToDo App API

## Description

Develop a web api for ToDo app, make application design for backend part, collaborate in the team.
Repo <https://github.com/tkach-code/RefTodoApi>

### Steps

Project discussion. ToDo application. Save data in the database, display data on the web page.

Two developers in the team, one frontend, other backend. How to communicate and collaborate.

#### Step 1

Agree on OpenAPI specification document. Source control it. Display in SwaggerUI.

Develop specification in VSCode, display in Swagger, use code generation tools to make mock apis.

Demo: <http://localhost:8000/docs>

#### Step 2

Develop database.
Docker for everything.
Postgres, todo_items table. Schema and data delivered by infra.

``` bash
make db-up
make db-reset
```

#### Step 3

Gateway.
Single entry point to API. API routing, API version control, Authentication, Requests correlation, Request logging, Rate limiting.

#### Step 4

Web APIs

| Backend | Language | Web framework | Database access |
| --- | --- | --- | --- |
| dotnet | C# (.NET 11) | ASP.NET Core Minimal APIs | Entity Framework Core |
| node | TypeScript (Node 26) | Fastify | Kysely (query builder) |
| go | Go 1.27 | standard library | sqlc (SQL compiled into Go code) |
| rust | Rust | axum | sqlx (SQL checked at compile time) |

All connected to the same database.
All implement same Open API spec.
All use Clean Code practices for application design.
URS's for Todo app

#### Step 5

APIs demo.
Demo node, demo dotnet, demo go, demo rust.

#### Step 6

APIs tests.

``` bash
make test-smoke
```

Http tests in VSCode
