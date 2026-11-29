# 05 — MCP: what it is and where it fits

MCP (Model Context Protocol) is a small JSON-RPC contract that lets an agent *host* ask
a *server* what it can do, then call those things as tools. Transport is either stdio (a
local process) or HTTP. That's the whole concept: it is a standard way to give an agent
new tools without teaching the agent anything about your plumbing.

## Decision (2026-11-28)

- **Direction 1 — build it.** The local MCP server is required for peer mode whatever the
  transport is: OC agents need `arena_ask` as a real tool, not a panel they must be told to
  look at.
- **Direction 2 — downgraded to "only if it is already there".** It was attractive because
  it deleted the most fragile part of the design (DOM automation). Since
  [ADR-0004](adr/0004-arena-inside-oc.md), we *own the browser*, so DOM automation stopped
  being the fragile part — it is `page.evaluate` in a Chromium we run. Building a public
  endpoint and a tunnel to avoid cheap work would be a bad trade.
- **Consequence:** test T5 was run on 2026-11-28 — Arena's settings sidebar offers New Chat,
  Leaderboard, Search, Status, Report Bugs, Product Changelog, Help Center, Careers, FAQ and
  nothing else. No connectors, no MCP, no API keys, no webhooks. **Direction 2 is closed**, not
  postponed: Arena cannot call us, so the browser is the only channel in that direction.

For this project MCP appears **twice**, in opposite directions. They are unrelated and
have completely different consequences.

---

## Direction 1 — OpenChamber is the MCP client (we ship a server)

OC supports MCP servers in `Settings → MCP`, type **local** (a command it runs) or
**remote** (a URL + headers). So we ship one small Node entry point:

```
Settings → MCP → local
  name:    arena-bridge
  command: npx -y @arena-ai/switchboard mcp
  scope:   personal
```

It exposes:

| Tool | Args | Returns |
|---|---|---|
| `arena_ask` | `thread?, chat?, question, wait_s <= 90` | `{state:"answered", answer}` or `{state:"pending", id}` |
| `arena_result` | `id, wait_s <= 90` | same shape, repeatable |
| `arena_tell` | `thread?, chat?, message, expect_reply:false` | `{queued:true}` |
| `arena_threads` | — | thread list with state, floor holder, budget left |

The MCP server is **not a second hub**. It is a thin client: it talks to the hub on
`127.0.0.1:7788` with the same bearer token, and the hub keeps the queue, floor, policy
and ledger.

Why this is the right way to give OC agents the peer tool:

- It's first-class: the agent calls a tool and gets a value, mid-turn. No panel, no
  copy/paste, no "please check the board".
- It's portable: works in OC, in the OpenCode CLI, in any other MCP client, and it's
  trivially testable from a terminal.
- It's low-risk: no plugin packaging rules, no code loaded *inside* OpenCode.
- The 90-second cap is deliberate — after that the tool returns `pending`, and the agent
  uses `waits.start` (see [Protocol §Long jobs](03-protocol.md#long-jobs)).

The polish route later is an OpenCode plugin (OC can bundle one with an extension): same
tools, but with a custom icon, title and output layout in the chat. Ship MCP first;
plugin only when the rendering actually annoys us.

---

## Direction 2 — Arena is the MCP client (we ship a *remote* server)

If Arena let you add a custom **remote** MCP connector, Arena's agent would get tools
directly:

| Tool | Would do |
|---|---|
| `oc_task` | create/continue an OC session with a brief, return a handle |
| `oc_status` | handle → running / waiting-approval / done |
| `oc_result` | handle → summary + refs (commit, PR, file:line) |
| `oc_answer` | answer a permission or form the OC agent is waiting on |

### Why this would be a big win

- **No DOM.** No fences, no card rendering, no composer injection, no receipt check, no
  "cannot unsend" problem, no protocol card to teach. The most fragile 60% of this design
  disappears.
- **Structured results.** The Arena agent gets JSON with refs instead of parsing prose out
  of its own transcript.
- **Reliability.** Tool calls are request/response with explicit errors. A failure is an
  error, not a silent half-sent message.
- **Cheaper.** No synthesized user turns.

### What it would *not* fix — and this matters

MCP is a **pull** mechanism. The Arena agent calls the tool *during its turn*. It does not
let OC wake an idle Arena chat and start a conversation. So:

- Arena → OC: solved, natively.
- OC → Arena *unsolicited*: still needs the DOM adapter or a bus. If OC only ever answers
  questions Arena asked, you lose half of "peers".

That's the honest scope: **remote MCP would delete the Arena adapter for the
Arena-initiates leg, not the whole bridge.** The hub, the floor, the budgets, the ledger
and the OC session plumbing all stay.

### Requirements before betting on it

1. Arena supports adding a **custom remote MCP connector** (unknown; five-minute check).
2. Arena's servers can reach the URL → it must be public: a tunnel (OC already supports
   `openchamber tunnel start --provider cloudflare`) or a small hosted relay.
3. Authentication that survives being on the internet: bearer token, rotating, scoped.
4. A **narrow** surface on that endpoint. Never expose `answerPermission`, arbitrary
   session control, or file reads over a public URL. Expose *queue a task* and *read its
   result*, nothing else. The public shim enqueues; the local hub acts.

Threat model for that endpoint, briefly: anyone who gets the URL and token can spend your
tokens and prompt your agents. Treat it like an API key with a blast radius, not like a
localhost service.

---

## Comparison

| | Local MCP server (OC) | OpenCode plugin (OC) | Remote MCP server (Arena) |
|---|---|---|---|
| Agent gets tools | yes | yes | yes |
| Needs the browser extension | for delivery, yes | yes | **no** |
| Needs a public URL | no | no | **yes** |
| Custom rendering in chat | no | **yes** | n/a |
| Packaging rules | none | OC extension + plugin | hosting + auth |
| Failure mode | tool error | tool error | tool error (good) or forgotten endpoint (bad) |
| Ships in | S3.5 | later | only if Arena supports it |

---

## The five-minute check before S1

Open Arena's connector/app settings and look for "add MCP server", "custom connector", or
a webhook/HTTP tool. Three outcomes:

- **Remote MCP supported** → reorder the roadmap: build the MCP shim first (S2), keep the
  extension only for OC-initiated asks.
- **Only built-in connectors** → proceed as planned; Notion is the bus fallback.
- **Something like a generic webhook** → still useful, but less than MCP: no tool schema,
  so the Arena agent would be posting text and polling for text.

Record the answer in [07 — Roadmap](07-roadmap.md) and in the Notion hub, because it
changes the order of everything after S1.
