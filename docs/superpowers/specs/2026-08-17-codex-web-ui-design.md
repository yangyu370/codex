# Standalone Codex Web UI Design

Date: 2026-08-17
Status: Approved for planning

## Summary

Build a single-user Web UI for Codex that runs natively on Windows and remains
independent of the Codex source tree and release lifecycle. The application uses
React, TypeScript, Vite, and Bun. A long-running Bun service launches the
installed `codex.exe app-server --stdio` process and translates its JSON-RPC
protocol into a small, stable protocol owned by the Web UI.

The Bun service listens only on loopback. Cloudflare Access and Cloudflare
Tunnel provide authenticated remote access from the owner's other devices. The
browser never connects directly to Codex and never receives Codex credentials.

This document is stored in the Codex fork for review, but the application itself
will live in a separate `codex-web` repository.

## Goals

- Provide a practical daily-development UI for one owner.
- Create, list, resume, and use persistent Codex threads.
- Stream assistant messages, command activity, file changes, and task status.
- Select a model and an existing Windows working directory.
- Interrupt an active turn.
- Present command and file-change approvals and return approve or reject
  decisions to Codex.
- Remain usable across routine Codex CLI upgrades by isolating the raw
  app-server protocol behind a compatibility adapter.
- Support remote browser access through Cloudflare Access and Tunnel without
  exposing Codex itself.
- Run the production application with Bun; Node.js is not a production runtime
  dependency.

## Non-goals

- Multiple users, roles, shared threads, or per-user Codex credentials.
- A replacement for every feature in the official Codex clients.
- Direct browser access to Codex's experimental WebSocket listener.
- Bundling, downloading, or automatically upgrading Codex.
- Copying complete conversation history into an application-owned database.
- A general-purpose remote filesystem browser or terminal emulator.
- MCP and plugin management in the first release.
- Mobile-specific native applications.

## Architecture

```text
Remote browser
    | HTTPS / WebSocket
Cloudflare Access + Tunnel
    |
Bun service on 127.0.0.1
    |-- serves the Vite production build
    |-- exposes Web UI HTTP and WebSocket endpoints
    |-- owns browser state and protocol adaptation
    `-- spawns codex.exe app-server --stdio
                         |
                         `-- newline-delimited JSON-RPC
```

The implementation has three main units:

1. `client`: the React UI, state store, and WebSocket client.
2. `server`: the Bun HTTP/WebSocket service, Cloudflare Access validation,
   Codex process manager, and browser connection manager.
3. `shared`: the stable request, response, event, snapshot, and error types used
   between the React client and Bun service.

The Codex adapter is internal to `server`. No raw app-server payload is part of
the browser protocol. This boundary allows Codex-specific parsing and version
workarounds to change without rewriting React components.

The standalone project layout will be:

```text
codex-web/
|-- src/
|   |-- client/
|   |-- server/
|   `-- shared/
|-- public/
|-- tests/
|-- package.json
|-- tsconfig.json
|-- vite.config.ts
`-- bun.lock
```

## Runtime and Process Lifecycle

The Bun service owns one app-server child process. Browser connections do not
own the process, so refreshing a page or switching devices does not interrupt
Codex.

At startup, the service:

1. Resolves the Codex executable from an explicitly configured absolute path,
   then from the Windows `PATH`.
2. runs `codex.exe --version` and records the result for diagnostics;
3. starts `codex.exe app-server --stdio` with piped stdin, stdout, and stderr;
4. sends one app-server `initialize` request;
5. sends the `initialized` notification after a successful response; and
6. changes its readiness state to `ready` only after the handshake completes.

The configured executable is not copied into the Web UI installation. The
child inherits the service account's Codex configuration and authentication.
An optional `CODEX_HOME` setting may select a different existing Codex home,
but its contents are never sent to the browser.

App-server stdout is reserved for JSON-RPC. Stderr is captured separately in a
bounded diagnostic log. Malformed stdout lines are recorded as protocol errors
without being interpreted as user-visible assistant output.

If app-server exits unexpectedly, the service marks the active turn as
interrupted, rejects outstanding adapter requests, and starts a new app-server
with bounded exponential backoff. It does not automatically replay a user
message or approval because replay could repeat a command. A successful restart
restores access to persisted threads through `thread/list` and `thread/resume`.

On an intentional shutdown, the service requests interruption of an active turn,
closes app-server stdin, waits a short bounded grace period, and then terminates
the Windows child process if it has not exited.

## App-server Adapter

The adapter maintains:

- monotonically increasing JSON-RPC request IDs;
- a map of outstanding request IDs to result decoders;
- current app-server readiness and version information;
- loaded thread and active turn summaries;
- pending server-initiated approval requests; and
- a bounded ring buffer of protocol diagnostics.

The first release uses the app-server operations required for daily work:

- `model/list`
- `thread/list`
- `thread/start`
- `thread/resume`
- `thread/read`
- `turn/start`
- `turn/interrupt`
- the corresponding thread, turn, item, message-delta, command, file-change,
  token-usage, and approval events

The adapter validates envelope fields such as request ID and method strictly.
Payload decoders validate the fields the UI needs and allow additional unknown
fields. Unknown notifications are retained in the bounded diagnostic buffer and
otherwise ignored. A missing required field fails only the affected operation
or event stream, with a typed compatibility error.

Generated app-server TypeScript schemas may be used during development to check
fixtures, but they are not a runtime dependency and are not regenerated on the
owner's machine. The browser-facing types remain hand-owned by `codex-web`.

Unsupported-method and invalid-parameter responses are translated into feature
availability. The UI disables the affected action and shows the installed Codex
version instead of treating the whole service as unavailable.

## Browser Protocol and Reconnection

The Bun service exposes:

- `GET /api/healthz` for liveness;
- `GET /api/readyz` for app-server readiness;
- `GET /api/bootstrap` for the initial authenticated application snapshot; and
- `/ws` for commands, correlated results, snapshots, and live events.

Browser WebSocket messages use four stable envelope kinds:

- `request`: a browser request ID, a Web UI method, and parameters;
- `response`: the same browser request ID and either a result or typed error;
- `event`: a sequence number, event type, and normalized payload; and
- `snapshot`: the complete bounded state needed to render after connecting.

The snapshot contains service status, installed Codex version, available models,
thread summaries, current loaded thread, active turn summary, accumulated visible
items for that turn, and pending approvals. It contains bounded UI state, not an
unbounded transcript.

Events have process-local sequence numbers. A brief network interruption may be
filled from a bounded event buffer when the requested sequence is still present.
Otherwise the server sends a fresh snapshot. Durable history is always reloaded
from Codex rather than reconstructed from WebSocket events.

## Threads, Turns, and Working Directories

Codex remains the source of truth for thread history and persistence. The Web UI
does not maintain a second conversation database.

- New conversations use `thread/start`.
- Existing conversations use `thread/list`, followed by `thread/resume` when
  selected.
- User input uses `turn/start`.
- Stop uses `turn/interrupt`.
- Streaming item events build the live view for the active turn.
- A completed turn is refreshed from Codex when necessary to reconcile dropped
  or reordered UI events.

The first release accepts a manually entered Windows absolute path and offers a
bounded list of recently successful paths. The server normalizes the path and
requires it to exist and be a directory before passing it to Codex. It does not
enumerate arbitrary drives or directories for the browser.

Recent directories and UI preferences may be stored in a small application
settings file. Credentials, complete messages, command output, and file contents
are not persisted there.

## Approvals

Server-initiated approval requests are stored by their original app-server
request ID and converted to a normalized approval object. The object includes
the thread and turn, approval kind, reason, working directory, command details,
file-change summary or diff when supplied, and the decisions supported by the
installed Codex version.

All authenticated browser connections receive pending approval snapshots and
updates. Any connected device may decide an approval. The first valid decision
atomically claims the pending request and is sent to app-server using the
original JSON-RPC request ID. Later decisions receive an `alreadyResolved`
result and update their UI from the authoritative resolved state.

The service never auto-approves. If no browser is connected, an approval remains
pending until Codex cancels or times it out, the owner reconnects and decides it,
or the app-server process exits. App-server exit resolves remaining approvals as
`interrupted` locally.

## User Interface

The desktop layout uses three regions:

- left: new thread, thread search, and recent thread list;
- center: conversation items, streaming assistant output, and composer; and
- right: current activity, command output, file changes, token status, and
  approvals.

The header shows service state, installed Codex version, selected model, working
directory, and an interrupt action while a turn is active. On narrow screens,
the three regions become tabs for threads, conversation, and activity.

The first release renders:

- user and assistant messages;
- bounded reasoning/status summaries that Codex exposes for clients;
- command start, output, completion, and failure;
- file-change summaries and read-only diffs;
- approval cards with only the decisions supported by Codex;
- turn completion, interruption, and error states; and
- connection and compatibility diagnostics.

Markdown is sanitized before rendering. Links do not receive privileged access
to the local service. Command output, diffs, and event lists have explicit item
and byte caps and use virtualized rendering where needed. When data is truncated,
the UI says so rather than silently dropping it.

## Security

The production Bun service binds to `127.0.0.1` by default. Cloudflare Tunnel
targets that loopback address. Codex app-server does not listen on a network
socket and is never directly exposed through the tunnel.

Production authentication fails closed. The service validates the
`Cf-Access-Jwt-Assertion` signature against the configured Cloudflare Access
team keys, validates issuer, expiry, and configured application audience, and
requires the configured owner email. WebSocket upgrades receive the same check.
The production service refuses to start if its Cloudflare Access audience,
team domain, or owner email is missing.

An explicit development authentication mode is permitted only while listening
on loopback. It does not accept non-loopback binding. WebSocket connections must
also pass an Origin allowlist derived from the configured public application URL
or the local Vite development URL.

The browser never receives Codex auth files, API keys, Cloudflare JWTs, the full
child environment, or unrestricted filesystem APIs. Logs redact authorization
headers, Access assertions, known credential fields, and configured secret
environment variables. Approval actions are auditable in a bounded local log,
including timestamp, decision, thread, turn, and device connection ID, but not
credential material.

## Error Handling

Errors exposed to React use stable categories:

- `notReady`
- `notAuthenticated`
- `invalidRequest`
- `codexUnavailable`
- `codexRejected`
- `compatibilityError`
- `interrupted`
- `alreadyResolved`
- `internalError`

Each error has a safe user-facing message, retryability, and a diagnostic ID.
Detailed child stderr and raw payloads remain server-side. Requests have bounded
timeouts appropriate to their operation; an interactive turn is governed by
turn events rather than a short request timeout.

If the browser disconnects, Codex continues the active turn. Reconnection uses
the event buffer or a snapshot. If Bun itself restarts, the owner can resume the
persisted Codex thread, but an in-flight turn is reported as interrupted and is
not replayed.

## Testing Strategy

Server unit tests run with `bun test` and cover JSON-RPC correlation, tolerant
decoding, unknown notifications, feature availability, event buffering,
redaction, path validation, and atomic approval decisions.

A fake app-server executable provides deterministic integration fixtures for:

- initialization and readiness;
- thread creation, listing, resume, and turn streaming;
- command and file-change activity;
- approval request and response correlation;
- multiple browser devices racing to approve;
- browser disconnect and snapshot recovery;
- malformed messages and unsupported fields; and
- child crash, restart backoff, and refusal to replay work.

React component tests cover the thread list, composer states, streaming messages,
activity rendering, approval cards, truncation indicators, and diagnostics.
Playwright covers the primary path from authenticated bootstrap through creating
a thread, receiving streamed activity, deciding an approval, and completing a
turn, using the fake app-server.

A separate Windows smoke test uses an installed real `codex.exe app-server
--stdio` to verify executable discovery, initialization, model listing, and a
temporary thread lifecycle. It is manual and is not part of the normal test run,
so routine tests neither contact a real model nor consume account quota.

## Development and Deployment

The project uses Bun for package installation, scripts, tests, and the production
server. Vite provides React development hot reload and produces the production
static assets. Expected commands are:

```text
bun install
bun run dev
bun test
bun run build
bun run start
```

In development, Vite proxies API and WebSocket traffic to the Bun service. In
production, one Bun process serves the Vite build and all backend endpoints.

The first release includes a PowerShell launcher suitable for Windows Task
Scheduler. Starting Bun at user login and running `cloudflared` as its own
Windows service are deployment concerns; the Web UI does not install or manage
Cloudflare Tunnel. The tunnel origin is the loopback Bun address, and Cloudflare
Access holds the single-owner email policy.

## Acceptance Criteria

The first release is successful when the owner can:

1. open the application locally or through Cloudflare Access;
2. see whether the configured Codex installation is ready and which version is
   running;
3. select an existing Windows directory and model;
4. create or resume a Codex thread;
5. send a prompt and observe streamed messages, command activity, and file
   changes;
6. approve or reject a pending operation from either of two connected devices;
7. interrupt an active turn;
8. refresh or briefly disconnect a browser without restarting Codex;
9. recover access to persisted threads after an app-server restart; and
10. receive a clear compatibility diagnostic instead of a blank or crashed UI
    when an installed Codex version lacks a required method or field.

