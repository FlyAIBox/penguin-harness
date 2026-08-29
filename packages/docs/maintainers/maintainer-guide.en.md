# PenguinHarness Maintainer Guide

[中文版](maintainer-guide.zh.md)

This guide is the code-first map for maintainers responsible for the product path across
`packages/core`, `packages/server`, and `packages/web`. It is intentionally not part of the
public documentation navigation. Its content is public-safe, but its audience is maintainers.

## How to use this guide

When sources disagree, use this order:

1. a reproducible runtime behavior and the test that protects it;
2. the implementation and exported or wire contract;
3. the public documentation;
4. comments and historical prose.

Treat a mismatch as documentation or design debt. Do not silently rewrite the observed behavior
as the intended design. The existing focused pages remain the detailed protocol references:
`content/architecture.*.md`, `agent-loop.*.md`, `interfaces.*.md`, `message-flow.*.md`,
`sessions-and-traces.*.md`, `server-boot.*.md`, and `web-app.*.md`.

## System in one picture

```text
Browser
  React state + localStorage
       │ REST commands                  ▲ SSE OmniMessage + server_event
       ▼                                │
Server App (hot-swappable business generation)
  Hono routes → services → SessionManager → ChannelHub
       │                 │                    │
       │                 ├─ SQLite control/index/aggregate plane
       │                 └─ in-memory run/approval/queue plane
       ▼
Core SDK
  Agent → Session → ContextEngine
                    ├─ LLMInterface → AgentHub → providers
                    └─ EnvironmentInterface → tools / MCP / subagents
       │
       └─ file plane: Project config, Agent State, Trace, scratchpad, Workspace
```

There are three independent spines:

- the **execution spine** in core turns OmniMessage input into model requests, approvals, tool
  execution, retries, compaction, and streamed OmniMessage output;
- the **resident control spine** in server owns authentication, authorization, the session
  registry, scheduling, messaging connectors, usage/error recording, and live fan-out;
- the **interaction spine** in web issues commands through REST and reconstructs a coherent view
  from Trace-backed history plus the live SSE tail.

The CLI embeds core directly. Desktop runs the same server and Web App inside an Electron shell;
neither is a second engine.

## Package and dependency boundaries

| Package | Owns | Important boundary |
| --- | --- | --- |
| `core` | OmniMessage, Agent/Session composition, context loop, LLM and Environment contracts, file state, Trace recovery | Imports AgentHub for provider routing; has no Hono, React, auth, or multi-user policy |
| `server` | Process lifecycle, runtime/platform split, Hono API, SQLite, auth, services, scheduler, messaging, terminal transport, SSE channels | Invokes core through `createAgent`, `Session.run`, and `Session.compact`; must not reimplement the loop |
| `web` | Browser interaction and rendering, route-level state, draft/preferences storage, stream reconstruction | Imports server API DTOs and core OmniMessage as types; communicates only over REST/SSE/WebSocket |
| `cli` | Terminal Human implementation and server launcher | Either embeds core or starts/imports server; not a separate persistence model |
| `desktop` | Electron lifecycle, login/shutdown/update bridge | Runs the unchanged server and Web App |

The most important public seams are:

- `@prismshadow/penguin-core`: the SDK barrel;
- `@prismshadow/penguin-core/interfaces`: LLM and Environment contracts;
- `@prismshadow/penguin-core/kernel`: the small Park/boot/upgrade kernel shared by server and web
  platform code;
- `@prismshadow/penguin-server/api`: DTO types consumed by web as type-only imports;
- OmniMessage: the shared message envelope used by the engine, Trace, SSE, CLI, and Web reducer.

## Runtime composition and ownership

### Process runtime versus App generation

The server deliberately has two lifetimes.

The process runtime, assembled by `bootAppDeps` in `server/src/app.ts`, owns objects that must have
one identity per process or survive a hot push:

- the SQLite handle;
- resolved server config;
- `ChannelHub`;
- HMR host and resource registry;
- process-scoped auth values and local API token;
- proxy dispatcher control;
- optional desktop service;
- loaded extension host.

The hot-swappable App generation is created by `platformImpl.create` in
`server/src/hmr/platform.ts`. It claims the runtime capabilities and rebuilds the business graph:
repositories, auth policy, services, `SessionManager`, scheduler, messaging bridge, and Hono
routes. All business requests are offered to the current generation through the HTTP seam.

The capability handshake in `server/src/hmr/capabilities.ts` is structural: a platform claims a
named family and required members. A missing, partial, or incompatible runtime is refused before
the new App serves a request.

### Hot-update resource fates

Every stateful resource must be classified when a feature is added:

| Fate | Current examples | Maintainer rule |
| --- | --- | --- |
| Delivered/adopted | SQLite/config/channels/HMR/desktop runtime singletons; terminal processes with compatible interfaces | Preserve identity or adopt by handle only after compatibility checks |
| Suspended and rebuilt | scheduler, messaging connections, services, repositories | Stop old generation, rebuild from durable intent |
| Aborted and recreated on demand | agent runs, approvals, cached Session environments, background commands | Drain within the bounded grace period; recovery comes from Trace, not the old object |
| Deliberately ephemeral | OAuth PKCE flows, scan tasks, preview signing key | Restart or push may invalidate them; the UI must make retry safe |

A platform change is incomplete until its new stateful resource has an explicit fate in
`hmr/platform.ts`.

## Data architecture

### File plane: editable definitions and replayable history

The data root is `PENGUIN_HOME`, defaulting to `~/.penguin/data`.

```text
<root>/
├── web.db                         # server control/index/aggregate database
├── server.lock                    # one server per data root
├── api-token                      # boot-local API credential, mode 0600
├── install-id                     # stable install identity
└── <project>/
    ├── .project_config.toml       # models, credentials, defaults, command policy; 0600
    └── agents/<agent>/
        ├── agent_state/
        │   ├── system_config.yaml
        │   ├── AGENTS.md
        │   ├── .vault.toml        # command environment secrets; 0600
        │   ├── skills/
        │   ├── memory/
        │   └── schedule/*.toml    # declarative schedule intent
        ├── traces/<date>/<session>_<index>.jsonl
        ├── scratchpad/<session>/  # attachments, GOAL.yaml, full truncated tool output
        ├── workspaces/
        ├── benchmarks/
        └── snapshots/
```

Core uses atomic replacement for mutable config files. Trace is append-only JSONL. Its writer
serializes appends and makes each record one low-level write; tolerant readers ignore a truncated
tail and diagnose malformed interior lines.

### SQLite plane: authority, control state, indexes, and aggregates

`server/src/db/schema.ts` groups four kinds of records:

| Kind | Tables | Authority |
| --- | --- | --- |
| Identity and authorization | `users`, `auth_sessions`, `projects`, `project_members` | SQLite is authoritative |
| Session control/index | `agents`, `sessions`, `schedule_state`, `goal_state`, `messaging_bindings` | SQLite is authoritative for server/UI control state; Trace remains authoritative for replay |
| Observability aggregates | `usage_records`, `error_records` | Append/query store derived while runs execute |
| Rebuildable caches/preferences | `trace_files`, `trace_sessions`, `ui_prefs`, `server_settings` | Trace-index rows are rebuildable; preferences/settings are authoritative for their own UI/runtime concern |

The `sessions` row is not the conversation history. It is the server's authorization and product
index: project/agent/model/workspace, approval and thinking settings, title/archive/client flags,
Trace presence, fork count, and last activity. `Agent.resumeSession` reconstructs the executable
model context from the latest Trace shard and current Project/Agent configuration.

SQLite uses one synchronous `node:sqlite` connection, WAL, foreign keys, and a busy timeout. This
matches the single-process, local-first product model. `server.lock` prevents two server writers
and two schedulers from owning one data root.

### In-memory runtime plane

The following are intentionally not durable:

- loaded Session objects and per-Session mutex chains;
- current run/compaction abort controllers;
- pending approvals, steering, and queued follow-ups;
- live partial-message fragments;
- SSE channel buffers and subscriber sets;
- background command/subagent registries;
- OAuth/scan operations and preview tokens.

Do not add UI behavior that assumes these survive a process restart. If persistence becomes a
product requirement, define a disk format and compatibility policy explicitly instead of
serializing an implementation object.

### Browser plane

The browser keeps presentation and draft state in `localStorage`/`sessionStorage`: locale, theme,
selected Project/Agent, grouping and pinning, chat drafts, dock layout, composer mode, and terminal
selection. Authentication remains an HttpOnly server session cookie; Project/session truth comes
from the server. Stored browser values are validated and degrade to defaults when corrupt.

## Ordered server startup

`server/src/index.ts` is the startup table of contents:

1. load `.env`;
2. install the global proxy dispatcher;
3. resolve process configuration;
4. reject a second live server for the same data root;
5. load extensions, isolating failures per extension;
6. open SQLite, publish runtime capabilities, and boot the packaged/pushed platform;
7. apply proxy settings persisted in SQLite;
8. assemble the runtime Hono shell;
9. seed the admin and first-login flow;
10. listen and attach terminal WebSocket handling;
11. install signal and process-error handlers.

The hard invariants are: no outbound request before proxy installation, no database open before
the single-instance check, no platform boot before extensions/capabilities are registered, and no
request served before the business surface exists.

Graceful shutdown rejects new work, asks the current App to drain Session runs, stops listeners,
disposes HMR/resources and extensions, closes SQLite, then removes instance files. SIGKILL or
power loss bypasses that path; recovery rules below must still hold.

## End-to-end Task flow

### 1. Browser establishes a coherent read path

`useSessionStream` connects SSE before fetching history. Events arriving before history are
buffered. `GET /messages` returns a Trace-backed tail window plus a snapshot of live fragments and
a channel cursor. The stream controller deduplicates overlap and then becomes live.

### 2. Browser submits a command

`ChatPage` posts a Task over `POST /api/sessions/:id/tasks`. Session creation is a separate request.
Drafts are cleared only after the server accepts the Task. Files are validated, written under the
Session scratchpad, and represented to the model by attachment-path lines.

### 3. Server serializes the Session transition

The route performs a cheap precheck, then `SessionManager.startTask` takes the per-Session promise
mutex. It loads/resumes the core Session on demand, rejects concurrent work or queues a follow-up,
sets the runtime state to running, publishes input before status, and starts a background drive.

### 4. Core bootstraps and executes

The first `Session.run` lazily connects MCP servers, resolves tools, creates the LLM adapter, and
writes bootstrap records. `ContextEngine` then:

1. writes the user input and `request_begin`;
2. streams LLM fragments and complete messages;
3. asks for one approval per completed tool call;
4. runs allowed tools concurrently;
5. guarantees one complete output per committed tool call;
6. reorders tool results back to tool-call order before the next model request;
7. ends the Task when a turn has neither tool calls nor injected steering/background notices.

Complete messages and events are written to Trace as they enter the output stream. Partial
fragments and origin-tagged child messages are not written to the parent Trace. Each child has its
own Trace; the parent stores a subagent pointer.

### 5. Server fans out and records side effects

`SessionManager.drive` publishes every message to the Session `Channel`, maintains the live-tail
snapshot, records token usage and classified errors, registers child Sessions, and updates the
session index at run boundaries. In `finally` it clears live fragments, denies unresolved main
approvals, publishes idle, and starts the next queued follow-up or background completion notice.

### 6. Browser reduces the stream

The Web stream reducer aggregates partials, renders tools/subagents/compaction/usage, treats
streamed `task_state` as authoritative, and throttles React commits while preserving the final
delta. Manual approvals and abort/retry/steer/compact actions go back through REST.

## Failure, interruption, and recovery

| Failure | Behavior | Durable result |
| --- | --- | --- |
| User abort | AbortSignal reaches LLM/tools; engine closes interrupted content, writes `abort`, builds carry-over for the next run | Trace contains the structural close-out; carry-over is reconstructed on resume where possible |
| Retryable LLM outcome | Engine writes `request_end` with retry metadata and waits on capped exponential backoff; “retry now” only skips the wait | Every attempt is observable; only completed requests commit history |
| Fatal LLM outcome, including credential failure | Stop without automatic reconnect | Terminal `request_end` and error record |
| Tool or injected Environment exception | Boundary collapses it to exactly one fatal tool output | Tool-call pairing remains legal in Trace/history |
| Compaction failure | Original context remains; the threshold may trigger again later | Failed compaction span is recorded; no Trace rotation |
| SSE disconnect | Browser reconnects with `Last-Event-ID`; server replays from its bounded ring | No disk write is needed for a buffer hit |
| SSE buffer miss or server/channel restart | Server sends `resync_required`; browser refetches Trace-backed history and reconciles live tail | Trace/history becomes the baseline again |
| Process crash during Trace append | Tolerant reader drops only a torn tail record and skips diagnosed malformed records | Parseable committed history remains resumable |
| Process restart | Session runtime is rebuilt lazily from Trace; scheduler and messaging rebuild from durable intent | Pending approvals/steering/follow-ups and live fragments are lost; orphaned active goals are marked aborted in SQLite |
| Hot platform push | Compatible terminals/runtime singletons survive; scheduler/messaging rebuild; active agent work is aborted and drained | Trace is the recovery boundary; ephemeral flows restart |

Recovery requires the original Workspace directory and model configuration to still exist. A model
or Workspace is not silently substituted.

## Key product capabilities and their owners

| Capability | Primary owner | Load-bearing modules |
| --- | --- | --- |
| Agent SDK and programmable Human boundary | Core | `agent.ts`, `session.ts`, public barrels |
| Provider-neutral model execution | Core + AgentHub | `llm/generative-model.ts`, interface contracts |
| Built-in tools, MCP, approvals, command policy | Core; policy persisted/injected by server | `environment/`, `interfaces/`, server approvals |
| Subagents and background work | Core execution; server registration/live relay; web topology | `run-subagent`, SessionManager, chat stream model |
| Context compaction and recovery | Core | `context-engine.ts`, `trace/` |
| Multi-user Projects and roles | Server | auth/project services and SQLite repos |
| Goal mode and scheduled work | Core goal protocol + server orchestration | `core/goal`, `server/runtime/scheduler.ts`, goal repo |
| Messaging-channel bindings | Server | messaging bridge/connectors and `messaging_bindings` |
| Live Web conversation | Server + Web | Channel/SSE routes, stream controller/reducer |
| Usage, cost, errors, Trace analysis | Server + Web | recorder/services/repos and usage/Trace pages |
| Hot-distributed business platform | Core kernel + Server HMR | `core/kernel`, `server/hmr` |
| Terminal, files, previews, machines | Server + Web | terminal/services/routes and feature pages |

## Change-impact map

Before approving a cross-layer change, walk the matching row.

| Change | Inspect together |
| --- | --- |
| OmniMessage payload/event | core builders/types/Trace resume, server watcher/channel/API DTOs, web reducer/rendering, public protocol docs |
| Session lifecycle or status | core Session/engine, server SessionManager/routes/SQLite row, user and Session SSE events, web stream and list stores |
| Tool contract | interfaces, Environment close-out, approval policy, AgentHub conversion, Web tool card, Trace replay |
| On-disk Project/Agent/Trace shape | readers and writers, CLI/server callers, reset/migration choice, compatibility lifetime, bilingual docs |
| SQLite schema | schema plus `openDatabase` upgrade behavior, repos, deletion ordering, restart tests |
| HMR capability/resource | capability descriptor, live-object member check, park/adopt/dispose fate, rollback and drain tests |
| REST DTO or route | server API type, route/service/auth check, web type-only endpoint wrapper and consumer |
| SSE delivery | channel buffer/replay, route snapshot order, live-tail cursor, web connect-first controller and resync tests |

## Verification map

Use the narrowest evidence that can fail for the changed contract:

- Core loop/recovery: focused files under `packages/core/test/` such as `engine`, `resume`,
  `compaction`, `subagent`, and `environment` tests.
- Server Session/SSE/restart behavior: `session-manager`, `sse-stream`, `messages-live`,
  `session-state-events`, `db-upgrade`, `park-quiesce`, and route-specific tests.
- Web reconstruction: `stream-controller`, `stream-model`, chat feature tests, then the whole Web
  package for interaction-wide changes.
- Exported core types: build and repository typecheck before tests.
- Documentation-only changes: format check plus docs tests; still run behavior tests for any
  implementation claim newly documented.

For manual verification, always use an isolated `PENGUIN_HOME`; never point a development run at
`~/.penguin/data`.

## Maintainer risk register

These are maintenance risks, not claims that a user-visible defect currently exists.

| Priority | Risk | Evidence | Recommended next action |
| --- | --- | --- | --- |
| High | On-disk compatibility policy is distributed across tolerant readers, `ensureColumn`, and explicit legacy-format failures rather than one versioned migration ledger | `core/state`, `core/trace`, `server/db/database.ts` | Inventory every durable format, assign an owner/version/compatibility window, and add upgrade fixtures before the first stable release |
| High | Real-time correctness spans Trace, in-memory live fragments, Channel replay, REST snapshots, and the Web reducer | `channel.ts`, `live-tail.ts`, messages route, stream controller | Maintain failure-injection tests for connect-before-history, buffer eviction, channel epoch change, mid-stream refresh, and restart |
| High | Hot push has a large resource-lifecycle surface; an unclassified resource can leak, be double-owned, or be adopted incompatibly | `hmr/platform.ts`, `capabilities.ts`, kernel upgrade tests | Require an explicit delivered/suspended/aborted/ephemeral classification in every HMR-affecting review |
| Medium | Credentials and messaging secrets are plaintext at rest, protected mainly by file permissions/API masking and local-machine trust | Project config, Agent vault, `messaging_bindings.config_json` | Document the threat model; decide whether OS keychain/envelope encryption is a product requirement before remote/multi-tenant deployment |
| Medium | The local-first single process uses synchronous SQLite and large orchestration modules | `db/database.ts`, `app.ts`, `session-manager.ts`, `context-engine.ts` | Keep scale assumptions explicit; measure event-loop latency before raising concurrency or deploying over a remote/shared filesystem |
| Medium | Some user intent is intentionally ephemeral: approvals, steering, follow-up queues, active goal runners, OAuth/scan tasks | SessionManager and platform recreation | Make restart semantics visible in product copy and tests; persist only after a product decision defines conflict/replay rules |
| Medium | Source-of-truth language can drift because SQLite stores authoritative control facts and rebuildable indexes next to file-authoritative config/history | schema, Trace index, Project/Session services | Keep the ownership table in this guide current and reject vague “SQLite is only a cache” descriptions |

## First 30 days for a product technical maintainer

1. Reproduce startup, one Task, one tool approval, abort/retry, and restart/resume with an isolated
   data root.
2. Read one test from each verification group above and trace it to the production seam.
3. Own one small cross-layer change end to end, including DTO, recovery behavior, Web resync, and
   bilingual documentation.
4. Turn the high-priority risks into explicit team decisions or tracked work; do not start with a
   broad refactor.

## Evidence baseline

This edition was checked against the implementation and focused tests on 2026-08-29. Primary
entry points:

- Core: `core/src/index.ts`, `agent.ts`, `session.ts`, `engine/context-engine.ts`,
  `environment/environment.ts`, `trace/`, `state/paths.ts`.
- Server: `server/src/index.ts`, `app.ts`, `hmr/platform.ts`, `hmr/capabilities.ts`,
  `runtime/session-manager.ts`, `runtime/channel.ts`, `db/schema.ts`, and session routes.
- Web: `web/src/app.tsx`, `router.tsx`, `api/`, `features/chat/use-session-stream.ts`, and
  `lib/omni/stream-controller.ts`.
