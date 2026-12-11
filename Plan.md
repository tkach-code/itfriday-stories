# ToDo App

## Description

Develop ToDo app, make application design for backend part, collaborate in the team.
Repo <https://github.com/tkach-code/RefTodoApi>

## Plan

### Demo 1. Project init and backend

Project discussion. ToDo application. Save data in the database, display data on the web page.

Two developers in the team, one frontend, other backend. How to communicate and collaborate.

Step 1. Agree on OpenAPI specification document. Source control it. Display in SwaggerUI.
Develop specification in VSCode, display in Swagger, use code generation tools to make mock apis.

Demo: <http://localhost:8000/docs>

Step 2. Develop database
Docker for everything.
Postgres, todo_items table. Schema and data delivered by infra.
make db-up
make db-reset

Step 3. Gateway
Single entry point to API. API routing, API version control, Authentication, Requests correlation, Request logging, Rate limiting.

Step 4. Web APIs

| Backend | Language | Web framework | Database access |
| --- | --- | --- | --- |
| dotnet | C# (.NET 11) | ASP.NET Core Minimal APIs | Entity Framework Core (an ORM) |
| node | TypeScript (Node 26) | Fastify | Kysely (a typed query builder) |
| go | Go 1.27 | standard library `net/http` | sqlc (SQL compiled into Go code) |
| rust | Rust | axum | sqlx (SQL checked at compile time) |

All connected to the same database.
All implement same Open API spec.
All use Clean Code practices for application design.
URS's for Todo app

Step 5. APIs demo
Demo node, demo dotnet, demo go, demo rust.

Step 6. APIs tests
make test-smoke
Http tests in VSCode

### Demo 2. Frontend

To be done later.
Demo frontend build with openapi spec. Run in docker. Two versions: plain js and leptos. 
Demos are in my draw app.
Demo of draw app as a complete example.
Build 5 more versions of the ui app based on spec: React, Angular, Vue, Elm, and Blazor.

### Demo 3. Infrastructure and deployment

To be done later.
Local deployment with docker compose of production version (from pre built containers)
Prod deployment to Portainer with images from DockerHub.
Local k8s cluster with Podman with 3 nodes.

### Demo 4. Kubernetes cluster in AWS

To be done later.
Demo of K8S and Terraform. Deploy couple demo apps. Deploy Todo uis and apis from previous demos.

### Demo 5. Content management app system design.

Content app as an example of how system design is important.
