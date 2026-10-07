# `apps/api/src/app.ts`

## What This File Is For

This file builds the Fastify application. It is a backend composition root.

Plain-language responsibility:

- create the API server instance
- install shared infrastructure like CORS
- register route modules
- attach the realtime server

## Why This File Matters

This file teaches how the backend is assembled. Junior developers should study composition roots because they show architectural boundaries very clearly.

Broader concepts it teaches:

- modular route registration
- composition over giant single-file servers
- explicit wiring of HTTP and realtime boundaries

## Key Exports / Main Units

- `buildApp`
  Creates and configures the Fastify app, then returns it to the process entry point.

## How It Works

The flow is straightforward:

1. Create a Fastify instance with logging enabled.
2. Register CORS using values from `config`.
3. Register route modules one by one.
4. Attach Socket.IO to the underlying server.
5. Return the configured app.

The most important design detail is that route registration is modular. Each route file owns a feature slice, while this file only owns assembly.

## How It Connects To Other Files

Inbound relationships:

- `apps/api/src/index.ts` calls `buildApp()` and starts listening.

Outbound relationships:

- Imports route slices from `apps/api/src/routes/*`.
- Imports configuration from `apps/api/src/config.ts`.
- Imports realtime wiring from `apps/api/src/realtime/socket-server.ts`.

Important contracts:

- Each route module must behave like a Fastify plugin.
- Socket.IO must be attached after the Fastify server exists.

## Important Design Choices

- Composition root instead of inline setup in `index.ts`
  This makes startup logic easier to test and reason about.
- Thin top-level assembly
  This keeps feature logic out of the bootstrapping layer.
- Explicit route registration
  This is simple and readable, though less automatic than filesystem-based routing.

## Things A Junior Dev Should Notice

- There is no auth plugin. "The caller" is whatever `currentUserId` the store's seed names (`apps/api/src/data/seed.ts:745`, `user_maya`).
- There is no `setErrorHandler` and no request ID setup. The store throws plain `Error`s for "not found" and "not a member" (for example `store.ts:56`, `66`, `335`), and routes call `schema.parse(request.body)`, which throws a `ZodError`. Neither error carries a `statusCode`, so Fastify's default handler returns **500** for a missing record, a non-member, and a malformed body alike.
- `attachSocketServer(app)` (`app.ts:33`) registers no `onClose` hook, so `app.close()` does not shut Socket.IO down. That matters as soon as someone writes a test that builds and closes the app.
- Registration order can matter in some frameworks, so changes here should be deliberate.
- This file is intentionally boring. That is usually a good sign for a composition root.

## Code Review Lens

- Did a new route or plugin get registered in the right place?
- Are new cross-cutting concerns being added here instead of leaking into feature files?
- If startup behavior changes, is it still clear what happens before the server begins handling traffic?
- Is this file staying small, or is business logic starting to creep in?

## Common Change Scenarios

- Adding a new route module
  Also inspect whether it needs shared config, auth middleware, or realtime interaction.
- Adding global middleware
  Also inspect route behavior for side effects such as altered headers, CORS behavior, or logging.
- Adding observability or auth bootstrapping
  Also inspect `index.ts`, route expectations, and the socket layer.

## Suggested Exercises

- Draw a dependency graph for everything `buildApp()` wires together.
- Identify one thing that belongs here and one thing that definitely does not.
- Propose where request ID middleware would be added.
- Explain why attaching Socket.IO here is cleaner than doing it in every route.
