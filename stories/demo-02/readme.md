# ToDo App UI

## Description

Demo frontend build with openapi spec. Run in docker. Two versions: vanila js and leptos.
[RefTodoUI](https://github.com/tkach-code/RefTodoUI)

Demos are in my draw app.

### Steps

Go with slides using Excalidraw
stories\demo-02\TodoWebUI-Demo.excalidraw 

#### Step 1

ToDo API.
Make overview of previous demo-01. Start backend stack.

In backend folder
```bash
make up
make test-smoke
```

Swagger [doc](http://localhost:8000/docs)

#### Step 2

Start with BFF

```bash
cd bff
npm install
npm run dev
npm test
```

BFF listening on http://localhost:3000

BFF forwards requests to GW
curl localhost:3000/api/v1/todos

BFF aggregates and reshapes requests to GW
curl "localhost:3000/bff/todos?view=today&today=2026-12-11"

#### Step 3

Demo of vanila-js app

```bash
cd apps/vanilla-js
npm run dev
npm run test:e2e
```

docs\education\vanilla-js.md

#### Step 4

Demo of simple Leptos app [RefLeptosDemo](https://github.com/tkach-code/RefLeptosDemo)

#### Step 5

Demo of todo in Rust with Leptos.

```bash
cd apps/leptos
cargo install --locked trunk
trunk serve
npm run test:e2e
```

docs\education\leptos.md

[Leptos book](https://book.leptos.dev/)

#### Step 6

Run all in docker compose

```bash
make up
make down
```

#### Step 7

Demo of draw app as a complete example.

[RefTasks](https://github.com/tkach-code/RefTasks)

#### Step 8

- Proposition to apply to all Frontend jobs.
- Watch high level intros to React, Angular, Vue, ...whatever.
- Be Frontend agnostic.
