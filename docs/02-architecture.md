# 02 — Architecture

## Shape

Star topology. One broker, adapters at the edges.

```
   ┌──────────────┐        ┌────────────────────────────────┐
   │ Arena chat   │        │  OpenChamber (desktop)         │
   │ (planner /   │        │   ┌──────────────────────────┐ │
   │  reviewer)   │        │   │ bridge extension         │ │
   └──────┬───────┘        │   │  panel  ← live thread    │ │
          │ DOM            │   │  service ← THE HUB       │ │
   ┌──────┴───────┐  ws    │   │   queue · ledger · floor │ │
   │ browser ext  ├────────►   │   policy · audit log     │ │
   │ (Arena       │        │   └────┬──────────┬──────────┘ │
   │  adapter)    │◄────────┤        │ prompts  │ events   │
   └──────┬───────┘        │   ┌────▼──────┐   │          │
          │ tabs           │   │ OC session│◄──┘          │
   ┌──────▼───────┐        │   │ per thread│              │
   │ other Arena  │        │   └───────────┘              │
   │ chats        │        └────────────────────────────────┘
   └──────────────┘
```

Not a mesh. Chats never talk to chats directly; everything is routed, counted and
logged by one component that both sides trust to be dumb.

## Components

| Component | Runs where | Job | Deliberately does *not* |
|---|---|---|---|
| **Arena adapter** (browser extension) | your browser | read an Arena thread, detect a complete turn, render `oc` cards, type + send a turn, confirm it landed | hold state, decide policy, retry | 
| **Hub** (OC extension service) | OC, `127.0.0.1:7788` | queue, dedupe, floor state, policy, hop/spend budgets, audit log, SSE to the panel | talk to Arena directly |
| **OC adapter** | inside the hub | `sessions.start/send/status/lastReply`, `sessionEvents`, `waits`, `answerPermission/Form` | expose OC internals to Arena |
| **OC agent tool** (local MCP server) | OC, spawned by MCP config | give OC agents `arena_ask` / `arena_result` / `arena_tell` | be a second hub — it's a thin client of the hub |
| **Panel** | OC right rail | live thread, pending approvals, budgets, kill switch, audit tail | be required for anything to work |

## Why the hub lives inside the OC extension

- OC already spawns and supervises the process, restarts it, kills it on uninstall, and
  hands it a loopback port + bearer token. Zero install friction.
- It receives typed events for free — `turn-finished` with the reply, `permission-asked`,
  `question-asked` — which is exactly what a broker needs.
- The panel is the dashboard, inside the app you're already in.
- No tunnel, no relay, no public URL, no extra daemon at login.

Trade-off accepted: the hub only exists while OC runs. That's fine — if OC is closed
there is nothing to delegate to. The Arena side queues in the extension until the hub
reappears.

If OC ever moves to a remote box, the hub moves to the browser side and rides OC's
existing Private Relay. Same protocol; see [ADR-0001](adr/0001-hub-in-oc-extension.md).

## The two open forks (explained plainly)

These are the two things flagged as unresolved in discussion. Spelled out because they
were not clear.

### Fork 1 — where the Arena pane lives  *(resolved 2026-11-28)*

Something has to *see* an Arena chat and *type* into it. There were two candidates:

**A. A browser extension** (was: Chrome/Edge, now would be Firefox): your real tabs, a side
panel, a second app.

**B. Arena inside OpenChamber's own browser**: a pane next to the chat, one window.

Research (see [09 — Arena inside OC](09-arena-inside-oc.md)) found that OpenChamber does
not merely *allow* B — it has a first-class contract for it:

- `provides: ["browser"]` lets an extension run the browser and answer the twelve
  `browser.*` actions the agent tool uses. Default is "act on the tab the user sees";
  `browser.open` opens a background tab and returns a `tabId`, so multiple Arena chats are
  addressable.
- `surface: true` shows that browser inside OC's rail panel as a live picture, replays the
  user's pointer/keyboard into it, and arbitrates control ("Hand back to agent").
- The panel is a **real Chromium view, not an iframe**, so a site that refuses embedding
  still loads, and because *we* run the browser, automation is `page.evaluate` rather than
  synthetic DOM events in someone else's page.

**Decision: B.** One OC extension owns the pane, the browser, the hub and the automation.
Firefox stops being a constraint entirely — it stays your browser for everything else. The
Firefox add-on survives only as the fallback if Arena's login refuses an automated
Chromium (tests T1/T2). Recorded in [ADR-0004](adr/0004-arena-inside-oc.md); ADR-0003 is
superseded on ordering, not on reasoning.

The four-function `ArenaAdapter` interface stays — it is now implemented over CDP.

### Fork 2 — cost has flipped sides

In a delegation-only design, the expensive half is OC: every task is a coding turn.
In **peer** mode that reverses, and it's worth being concrete:

- An **Arena turn** is a full model turn on your account: it can be long, it draws on
  plan limits, and it can't be interrupted from outside. It's the scarce resource.
- An **OC turn** runs against your local provider quota and is comparatively cheap.

So "OC asks Arena a quick question" is *not* cheap — it costs an Arena turn, and the
usual peer behaviour (ask three small clarifying questions, one after another) would
burn three of them. Hence two design rules:

1. **Budget in Arena turns**, per thread (`max_arena_turns`), not in total hops.
2. **Batch asks.** The hub holds OC's queued questions for a short window and sends them
   as one envelope: `questions: [{id, q}, …]` in, `answers: {id: a}` out. Three answers
   for one turn.

A useful sanity figure: at ~10 Arena turns/hour of sustained collaboration you're
already having an intense session. If the bridge is doing more than that, it's chatting,
not working.

## Data flow, one round trip

1. Arena agent writes a fenced `oc` block. The adapter detects a finished turn, parses
   the envelope, and POSTs it to the hub. `state: queued` renders inside the chat.
2. Hub checks: dedupe on `id`, floor, policy, budgets, secrets. Then it either asks the
   human (L0/L1) or proceeds.
3. Hub calls `sessions.start` (new thread) or `sessions.send` (existing), and records the
   envelope as in-flight.
4. OC works. `turn-finished` arrives with the reply. Hub truncates to the envelope's
   `max_chars`, attaches refs (commit, PR, file:line), and emits to the adapter.
5. Adapter types the reply as a user turn, sends it, and **verifies a receipt** (a user
   bubble appeared and the assistant started streaming). No receipt → thread goes dirty.
6. Arena's agent picks up the reply in its next turn and continues.

Total: 1 Arena turn + 1 OC turn per hop. That's the floor, and the design should never
need two of either per hop.

## Deployment (v1)

- OC desktop on the same machine as the browser. Confirmed.
- Hub binds `127.0.0.1:7788` only. Token pasted once into the extension's options page.
- Extension `host_permissions`: `http://127.0.0.1:7788/*` and `https://arena.ai/*`.
  Nothing else.
- No tunnel, no relay, no inbound from the internet, no telemetry.
