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

### Fork 1 — where the Arena pane lives

We need something that can *see* an Arena chat and *type* into it. Two ways:

**A. A browser extension (Chrome/Edge).**
You keep using Arena in your normal browser with your normal session. The extension adds
a small rail: thread state, pending cards, the bridge log. It also renders `oc` fences
inside agent replies as buttons.

- You see: your real tabs, unchanged, plus a side panel.
- Pros: works with the session you already have; survives OC being restarted; can drive
  several chats at once; the natural place for "type into a page".
- Cons: a second app and a second icon; a permission prompt nobody enjoys; DOM changes
  break it; you must be in the browser.

**B. Arena embedded in OpenChamber's own desktop browser pane.**
OC desktop ships a built-in browser and an extension can act as its *browser provider*.
Put arena.ai in a pane beside the chat.

- You see: one window. Arena on the left, OC session and bridge panel on the right.
- Pros: genuinely "integrated"; the whole loop is in one app; the adapter can be driven
  from the OC side with far stronger targeting than a content script fighting React.
- Cons: Arena needs a second login in that pane (its own cookie jar); you're automating a
  page inside the app that is doing the automating, so a DOM breakage feels like OC
  broke; the pane is tied to OC's lifecycle; `provides: ["browser"]` is a heavier
  permission and a smaller ecosystem.

**Recommendation:** build **A** first, behind a swappable `ArenaAdapter` interface
(detect turn end / read thread / render card / inject + send / confirm receipt). Then
add **B** as a second implementation of *the same four functions*. Doing both at once is
how this project dies; doing neither is how it never ships. Decided in
[ADR-0003](adr/0003-arena-adapter-first.md).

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
