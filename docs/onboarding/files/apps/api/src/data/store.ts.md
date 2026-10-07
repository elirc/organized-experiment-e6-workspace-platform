# `apps/api/src/data/store.ts`

## What This File Is For

This file implements the in-memory domain store for the running app. It is the closest thing this repo currently has to a domain service layer.

Plain-language responsibility:

- hold server-side state
- expose read models for routes
- perform writes and derived updates
- enforce a small amount of business behavior

## Why This File Matters

This is arguably the most important backend file to study because many meaningful behaviors live here instead of in the routes.

Broader concepts it teaches:

- centralizing mutation logic
- separating transport validation from business behavior
- handling derived state and side effects

## Key Exports / Main Units

- `MemoryStore` (`store.ts:34-504`)
  Class that owns mutable in-memory state and exposes read/write methods. Its state is a field initializer, `createSeedState()` (`35`). There is no constructor parameter, so a test cannot inject its own seed.
- `store` (`506`)
  Singleton instance used by routes and realtime handlers.
- `deriveInboxSummary` (`22-26`, module-private)
  Small helper that counts unread, archived and direct-message notifications for one `memberId`.
- `stamp` (`28-32`, module-private)
  Helper for generating audit-style timestamps and creator fields.

## How It Works

The class starts with `createSeedState()` and mutates that state in memory over time.

Read behavior examples:

- `getWorkspaceBootstrap(...)`
  Aggregates many module slices into one frontend-friendly response.
- `getTrackerSnapshot(...)`
  Builds the tracker read model.
- `listNotifications(...)`
  Filters notifications by current member and optional query filters.

Write behavior examples:

- `createWorkspace(...)`
  Creates both a workspace and an owner membership.
- `createMessage(...)`
  Supports idempotency via `clientMessageId`, mutates unread counts, and appends an activity event.
- `createIssue(...)` and `updateIssue(...)`
  Delegate to `ensureActionItemForIssue(...)` to maintain a planner-side invariant.

The most important branch is `ensureActionItemForIssue(...)`. It encodes a cross-module rule:

- only assigned issues in a `todo` status category trigger action-item creation
- repeated events should update existing derived state instead of duplicating it

## How It Connects To Other Files

Inbound relationships:

- Route files call store methods after validating request input.
- `apps/api/src/realtime/socket-server.ts` calls store methods for socket-originated events.

Outbound relationships:

- Depends on `apps/api/src/data/seed.ts` for initial state.
- Depends on shared types from `packages/domain/src/types.ts`.

Important contracts:

- `getWorkspaceBootstrap(...)` must remain aligned with frontend expectations.
- `getCurrentMemberId(...)` is part of the current workspace access story.
- Store methods assume the singleton instance is the source of truth for the running process.

## Important Design Choices

- Singleton in-memory store
  Very simple for a demo, but not durable or horizontally scalable.
- Routes are thin, store is thicker
  Good for centralizing logic, but can make this file become too large over time.
- Aggregate read methods like `getWorkspaceBootstrap(...)`
  Helpful for frontend simplicity, but they create broad coupling.
- Derived write logic in the same class
  Easy to follow in one place, but requires discipline to keep invariants consistent.

## Things A Junior Dev Should Notice

- Many methods rely on `getCurrentMemberId(...)`, which means caller identity is implied rather than explicitly passed through every boundary.
- Some methods only validate existence, not deeper semantics.
- Example: a route may validate that `statusId` is a string, but the store is where semantic checks would need to live.
- This class mutates arrays directly. That is fine here, but it means order and duplication bugs are easy to introduce.
- `createMessage(...)` updates both chat state and activity state, so it is a multi-subsystem write.

## Code Review Lens

- Does a write update all related state?
- Is idempotency preserved for retried or repeated requests?
- Can the caller accidentally touch data from another workspace?
- Are helper methods staying focused, or is the store turning into a grab bag?
- Are broad aggregate responses still understandable and testable?

## Common Change Scenarios

- Adding a new field to a bootstrap response
  Also inspect the shared types and the frontend pages consuming that field.
- Changing issue-assignment behavior
  Also inspect tracker routes, planner UI, and seeded examples that assume the current invariant.
- Adding a new write path for messages
  Also inspect socket handlers and any unread/activity side effects.
- Replacing memory storage with database-backed repositories
  Also inspect route contracts, tests, and any code relying on mutation order.

## Suggested Exercises

- Trace how `createIssue(...)` can lead to planner changes.
- Trace how `createMessage(...)` affects both chat and activity data.
- Identify one method that is purely a read model builder and one that is a true business mutation.
- Propose a test for preventing duplicate action items on repeated assignment events.

## Verified Findings In This Snapshot

**The only access check is `getCurrentMemberId`** (`61-69`). It throws a plain `Error`, which surfaces as HTTP 500 rather than 403. There are no role checks anywhere in the class. Here is which public methods call it:

- Call it: `getWorkspaceBootstrap`, `createChannel`, `createMessage` (only after the dedupe shortcut), `addReaction` (only after the message lookup), `listNotifications`, `createProject`, `createIssue`, `createDocument`, `createActionItem`, `createContact`, `createCompany`.
- Do **not** call it: `updateWorkspaceSettings` (`106-113`), `listChannels`, `listMessages`, `updateNotification` (`266-276`), `listProjects`, `listIssues`, `getTrackerSnapshot`, `updateIssue` (`328-340`), `listDocuments`, `listDocumentRevisions`, `listActionItems`, `updateActionItem` (`442-455`), `listContacts`, `listActivities`, `listRelations`. Any of these runs for a non-member. The writes in this list matter most: anyone can rename a workspace or change its enabled modules, edit any issue, or mark another member's notification as read.

Other verified issues:

- **Bootstrap leaks other members' inbox.** `getWorkspaceBootstrap` filters `inbox.notifications` and `inbox.preferences` by workspace only (`126-127`), while the summary counts only the current member's items (`125`, `22-26`). With the seed data, Maya's bootstrap contains Arun's notification too, so the badge count and the list disagree. `listNotifications` (`250-264`) filters correctly, by member as well.
- **`createMessage` does not check the channel.** The `clientMessageId` dedupe (`186-197`) returns a match before any membership check. The channel is then found by id alone (`213`), not by `workspaceId`, so a message can name another workspace's channel and bump that channel's `unreadCount`. If no channel matches, the message is still stored, just without an activity entry.
- **`createIssue` trusts every reference** (`297-326`): project, type, status, assignee and labels are stored unchecked. The issue number is `count(issues in project) + 1` (`304`), so it repeats if issues are ever removed.
- **Missing records become 500s**, because `getWorkspace`, `addReaction`, `updateNotification`, `updateIssue` and `updateActionItem` all throw a plain `Error`.
- **Live objects leak out.** Methods return the state's own objects, so a caller that mutates a returned issue mutates the store.

The canonical repo (`elirc/e6`) later added a `requireMember` guard with role lists, a `StoreError` carrying `statusCode`, and per-member inbox filtering. None of that is in this snapshot.

## Exercise

Without running anything, sort every public method into "throws for a non-member" or "runs for anyone", using only `getCurrentMemberId` call sites. Then take the four unguarded **writes** (`updateWorkspaceSettings`, `updateNotification`, `updateIssue`, `updateActionItem`) and write down which HTTP route reaches each (`routes/workspaces.ts`, `routes/inbox.ts`, `routes/tracker.ts`, `routes/planner.ts`).
