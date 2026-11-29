# Docs — reading order

Status: **design phase, no code.** Nothing here is implemented yet; the documents are
the spec we're arguing about.

## Read in this order

| # | Doc | Read it if you want to… | Length |
|---|---|---|---|
| 01 | [Problem](01-problem.md) | understand why this is harder than "let the agents talk" | 5 min |
| 02 | [Architecture](02-architecture.md) | see the components, where the hub lives, and the two open forks | 8 min |
| 03 | [Protocol](03-protocol.md) | know exactly what crosses the wire, and who is allowed to speak | 10 min |
| 04 | [Transports](04-transports.md) | compare the four carriers, including Arena ↔ Arena | 8 min |
| 05 | [MCP](05-mcp.md) | understand the one shortcut that could delete half this design | 6 min |
| 06 | [Safety](06-safety.md) | reason about autonomy, cost, injection, and what stops a runaway | 10 min |
| 07 | [Roadmap](07-roadmap.md) | know what gets built first and which spikes gate it | 5 min |
| 08 | [FAQ](08-faq.md) | get a plain answer without reading the rest | 5 min |
| 09 | [Arena inside OC](09-arena-inside-oc.md) | understand the chosen architecture and its evidence | 8 min |
| 11 | [Test plan](11-test-plan.md) | run the tests that gate the build | hands-on |
| 10 | [Prior art](10-prior-art.md) | arena.ai-desktop, Arena's wire, the ToS question, and the transport we should use | 6 min |

ADRs (short, immutable decision records) live in [`adr/`](adr/):

- [ADR-0001](adr/0001-hub-in-oc-extension.md) — the hub lives inside the OC extension
- [ADR-0002](adr/0002-floor-invariant.md) — one floor holder per thread
- [ADR-0003](adr/0003-arena-adapter-first.md) — browser extension as the Arena adapter

## Status snapshot

- **Decided:** both directions as peers; one floor per thread; L2 default with L3 earned;
  OC desktop on this machine; **Arena lives inside OpenChamber** (browser provider +
  shared surface, ADR-0004); local MCP server for the OC-side tool; remote MCP downgraded
  to opportunistic.
- **Undecided / unknown:** whether Arena logs in and behaves inside an automated Chromium
  (tests T1/T2); whether Arena exposes any custom MCP or webhook (T5); whether the chat
  page survives a narrow pane (T1); whether UI automation of Arena is acceptable to you.
- **Owner action done:** repo renamed to `arena-ai-openchamber-integration` on
  2026-11-28; remote, redirect and push path verified.
- **Waiting on tests:** T1/T2 (Arena inside OC's Chromium) gate the build. Tests are run
  **one per message** — see [11 — Test plan](11-test-plan.md).
- **Not built:** everything. The first artifact is not the hub — it is test T1, which
  costs nothing and can invalidate the architecture.

## Working name

**Switchboard.** The hub is a switchboard: it does not think, it connects, holds the
line, and logs the call. Extension id will be `arena-bridge`, package
`@arena-ai/switchboard`.

## Vocabulary

| Term | Meaning |
|---|---|
| **Thread** | One collaboration between one Arena chat and one OC session, identified by `thread` |
| **Floor** | The right to speak/act on a thread; exactly one side holds it at a time |
| **Envelope** | The JSON object both sides exchange; the only thing that crosses the bridge |
| **Hub** | The broker: queue, ledger, floor state, policy, audit. Lives in the OC service |
| **Adapter** | A per-side translation layer: DOM for Arena, extension API for OC |
| **Hop** | One envelope crossing the bridge, in either direction |
| **Protocol card** | The short instruction text that teaches an agent how to speak envelope |
