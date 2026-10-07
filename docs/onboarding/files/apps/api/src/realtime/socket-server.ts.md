# `apps/api/src/realtime/socket-server.ts`

## What This File Is For

This file wires up the realtime server. It is a websocket/event adapter.

Plain-language responsibility:

- create Socket.IO event handlers
- join sockets to workspace-scoped rooms
- translate socket events into store mutations or broadcasts
- keep a small in-memory presence map for documents

## Why This File Matters

Realtime code is a different execution model from normal HTTP requests, and juniors often find that shift confusing. This file is important because it teaches where that boundary lives in this repo.

Broader concepts it teaches:

- room-based scoping
- callback acknowledgements
- using shared domain logic from multiple entry points

## Key Exports / Main Units

- `attachSocketServer(app)`
  Attaches Socket.IO to the Fastify server and registers event handlers.
- `PresenceEntry`
  Local event payload shape for document presence.
- `presenceByDocument`
  In-memory map tracking presence per workspace/document pair.

## How It Works

The function creates a Socket.IO server on top of the Fastify HTTP server, then handles three main flows:

- `workspace:join`
  Calls `store.getWorkspaceBootstrap(...)` as a lightweight membership/access check, then joins a room named `workspace:<id>`.
- `chat:send`
  Delegates message creation to the store, then broadcasts the resulting message to the workspace room.
- `doc:presence`
  Updates an in-memory presence map and broadcasts current presence entries to the workspace room.

The important idea is that the socket layer does not invent separate chat logic. It delegates to `store.createMessage(...)`.

## How It Connects To Other Files

Inbound relationships:

- `apps/api/src/app.ts` calls `attachSocketServer(...)`.

Outbound relationships:

- Depends on `apps/api/src/data/store.ts` for actual message creation and workspace checks.

Important contracts:

- Workspace room names must stay consistent.
- Socket payloads must match what the rest of the client/server flow expects.

## Important Design Choices

- Workspace-scoped rooms
  Good default for multi-tenant fanout.
- Callback-based acknowledgements
  Helpful for clients that need success/failure feedback.
- Reuse store logic
  Avoids duplicating chat behavior between HTTP and websocket paths.
- Local in-memory presence map
  Simple for a demo, but not sufficient for multi-instance deployment.

## Things A Junior Dev Should Notice

- The current membership check is indirect. It relies on `getWorkspaceBootstrap(...)` succeeding (`socket-server.ts:24`), which builds the whole workspace projection just to answer a yes/no question.
- That may be acceptable in a demo, but it is thinner than a real auth boundary. There is no socket authentication at all: the "member" is always the seed's `currentUserId`.
- `doc:presence` (`42-48`) is the weakest handler. It does no membership check, no validation, and no `try`. The `memberId`, `workspaceId` and `cursor` all come straight from the client payload (`45`). Any connected socket can therefore broadcast presence into **any** workspace room, even one it never joined, and can claim to be any member.
- On disconnect (`50-56`), the code deletes maps that are already empty, but it never removes the departing socket's entry. Because nothing ever removes entries, no map ever becomes empty, so the loop does nothing in practice. Presence is keyed by `memberId`, not by socket, so a stale cursor stays until the same member sends a new one.
- `workspace:join` and `chat:send` destructure their payload in the parameter list (`22`, `32`), before the `try`. A client that emits either event with no payload throws outside any error handling.
- Broadcast scope matters a lot here. A room mistake can become a data leak.
- HTTP CORS uses `config.origin` (`apps/api/src/app.ts:18-21`), but Socket.IO accepts any origin (`16-18`).

## Code Review Lens

- Does every emitted event stay inside the correct workspace scope?
- Is socket-originated behavior using the same business rules as HTTP behavior?
- Are retries or reconnects handled safely?
- Is presence state cleaned up correctly?
- Are callback errors useful and safe?

## Common Change Scenarios

- Adding a new socket event
  Also inspect whether the behavior already exists in store logic and whether room scoping is correct.
- Strengthening auth for room joins
  Also inspect route-level auth patterns and caller identity flow.
- Improving presence handling
  Also inspect worker or cache design if presence should survive across processes.

## Suggested Exercises

- Trace one `chat:send` event from socket handler to final broadcast.
- Identify exactly how a workspace room name is constructed.
- Find one reason the current disconnect handling could leave stale presence behind.
- Propose how you would test that one workspace never receives another workspace's broadcast.
- Rewrite `doc:presence` on paper so that the server derives `memberId` from `store.getCurrentMemberId(workspaceId)`, checks that the document exists in that workspace, and keys entries by `socket.id`. Then write the disconnect loop that removes exactly this socket's entries and broadcasts the shrunken lists. (The canonical repo, `elirc/e6`, later did this with a separate `PresenceRegistry`, which is not present in this snapshot.)
