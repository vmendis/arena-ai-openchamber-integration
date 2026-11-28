# 01 — The problem

## The workflow we're trying to fix

Arena is where thinking happens: broad research, specs, reviews, second opinions,
connectors to Notion/Slack/GitHub. OpenChamber is where work happens: a real repo, real
files, tests, diffs, commits.

Today the human is the transport. Copy the plan out of Arena, paste it into OC, wait,
copy the result back. That has three costs:

1. **Context loss at every hop.** OC never sees the conversation that produced the
   brief. Arena never sees the diff that answered it.
2. **No ledger.** "Which task did I hand to which session, and did it finish?" lives in
   your head and in scrollback.
3. **No waiting primitive.** You either babysit the tab or come back and hope.

## What each side can actually do

### OpenChamber — essentially solved

Verified against `packages/docs` and `packages/sdk/GUEST_SERVICES.md` at the time of
writing.

| Capability | What it gives a bridge | Limit |
|---|---|---|
| `contributes.service` | Host-spawned Node process, loopback port, bearer token, own data dir, full user access | requires an approval ("allow local service") |
| `contributes.sessionEvents` | Push: `turn-started`, `turn-finished` (with the reply, up to 64k chars), `permission-asked`, `question-asked` | at-least-once, **no persistence**, 30 s backoff on failure, stops after 10 min idle |
| `sessionControl` | `sessions.start`, `sessions.send`, `sessions.status`, `sessions.lastReply`, `sessions.stop`, `answerPermission`, `answerForm` | **60 prompts/hour per service** |
| `provides: ["opencode"]` | Read-only HTTP + SSE over OpenCode (sessions, messages, tool calls, live events) | writes are 403 by design |
| `contributes.waits` | An agent starts a wait and **ends its turn**; the service wakes it with one message later | interval 10 s–1 h; summary ≤ 2 000 chars |
| `contributes.instructions` | Text injected into what every agent reads, per directory | 4 096 chars |
| Panel + `emit()` + `host.storage` | A live UI inside OC for the thread | 30 events/s, 64k each |
| MCP servers (local or remote) | Arbitrary new tools for OC agents | configured by the user |

Two of these are the load-bearing ones and they're easy to miss:

- **`waits`** means an OC agent can delegate, *stop burning a turn*, and be resumed
  when the answer arrives. Without it every round trip keeps a session spinning.
- **`sessionEvents`** means the hub is *told* when a turn ends, instead of polling.

OpenChamber's own docs describe the motivating use case as "a messenger bridge". We are
not fighting the platform here.

### Arena — the actual constraint

Verified from inside an Arena agent session:

| Path | Reality |
|---|---|
| Agent → another Arena chat | no such tool |
| Inbound to a chat | nothing. A chat advances only when a human turn is sent |
| Public API for an existing chat | none available to the agent |
| Sandbox outbound network | allowlisted hosts only; a custom relay domain is unreachable |
| Sandbox **inbound** | ports are reachable from *your browser* via the preview URL, while a process runs — per-chat and ephemeral |
| `fetch_page` | can pull a URL as text — a possible GET-only "read" channel |
| Connected apps (Notion, Slack, GitHub…) | app-specific connectors; no generic HTTP/webhook tool |

## The three facts that decide the architecture

1. **Arena is turn-terminated.** Anything that pushes into a chat must synthesize a
   user turn in the UI. That sets the latency floor at "one Arena turn" and means an
   Arena send cannot be undone.
2. **The only universal Arena interface is the UI.** Not the API, not the sandbox. So
   the Arena adapter is a DOM adapter, and it must be swappable, because the DOM will
   change.
3. **The two sides are not peers in capability.** OC can be driven programmatically;
   Arena can only be driven through its front door. Any design that pretends otherwise
   (mesh topologies, chat-to-chat gossip) pays for it in credits and fragility.

## What follows

- One broker, at most two adapters, star topology. See [02 — Architecture](02-architecture.md).
- A protocol that survives an unreliable adapter and a turn-terminated peer. See
  [03 — Protocol](03-protocol.md).
- A cheap zero-code version we can run this week to learn the real latency and cost.
  See [07 — Roadmap](07-roadmap.md), step S0.
