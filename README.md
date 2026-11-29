# Switchboard

**A bridge between Arena.ai chats and OpenChamber agents.** Arena can hand work to a
real OpenChamber session and read the result; OpenChamber can ask an Arena chat a
question mid-turn and get an answer. Both sides see one thread, with one audit log.

> Status: **design phase — no code yet.** This repository holds the design, the
> protocol, and the roadmap. See [`docs/`](docs/README.md) for the reading order.
>
> Repo: `github.com/vmendis/arena-ai-openchamber-integration` (renamed from
> `aren-ai-…` on 2026-11-28; GitHub redirects the old name).
> Project hub (roadmap, spikes, decisions): Notion → **Arena.ai Hub → Switchboard —
> Project Hub**. Repo docs are canonical; Notion is the dashboard.

---

## Why this exists

The everyday workflow is: a chat in Arena thinks and plans, OpenChamber (OC) executes
against a real repo with real tools, and the human carries messages between them by
copy/paste. It works. It also throws away context at every hop, has no ledger, and
makes "wait, what did the other one say?" a scrolling exercise.

The obvious fix — "just let the two agents talk" — runs into one hard asymmetry:

| | Arena chat | OpenChamber |
|---|---|---|
| Can be given a new instruction by software | **No.** A chat advances only when a human turn is sent. No agent API, no webhook, no "message another chat" tool. | **Yes.** Extensions can start sessions, send prompts, answer permissions, and wake agents later. |
| Can call out to another system | Allowlisted network only | Full local access, plus MCP and extensions |
| Tool surface we can add to | None | MCP servers, OpenCode plugins, extension services |

So the work divides cleanly: **the OpenChamber side is already solved**, and the whole
problem is the Arena side, where the only universal interface is the chat UI itself.

---

## The shape

```
   ┌─────────────── OpenChamber (one window) ───────────────┐
   │  bridge extension                                      │
   │    hub: queue · floor · budget · policy · audit        │
   │      │                                                 │
   │      ├── OC session(s)                      (events)   │
   │      ├── tab 1 · Arena Master   ← surface, visible     │
   │      └── tab 2 · Arena Slave                (CDP)      │
   │                                                        │
   │  the Arena tab IS the pane: read, click, hand off      │
   └────────────────────────────────────────────────────────┘
```

One broker, adapters at the edges, star topology — not a mesh of chats.

---

## Decisions so far

| Decision | Choice | Record |
|---|---|---|
| Direction | Both, as peers, mid-turn in either direction | [ADR-0002](docs/adr/0002-floor-invariant.md) |
| Turn-taking | Exactly one side holds the "floor" per thread | [ADR-0002](docs/adr/0002-floor-invariant.md) |
| Hub placement | Inside the OC extension's local service (`127.0.0.1`, desktop app) | [ADR-0001](docs/adr/0001-hub-in-oc-extension.md) |
| Autonomy | L2 by default, L3 reachable through a per-thread trust ladder | [Safety](docs/06-safety.md) |
| OC-side agent tool | Local MCP server first, OpenCode plugin later | [MCP](docs/05-mcp.md) |
| Arena pane | **Inside OpenChamber**: extension = browser provider + shared surface (ADR-0004 supersedes ADR-0003) | [ADR-0004](docs/adr/0004-arena-inside-oc.md) |
| Browser engine | Chromium we run (CDP); Firefox stays your daily browser | [09](docs/09-arena-inside-oc.md) |
| Multi-endpoint | Arena Master + Arena Slave + OC sessions, all behind one hub | [04](docs/04-transports.md) |

---

## Docs

| Doc | What it answers |
|---|---|
| [00 — Index](docs/README.md) | Reading order, status, glossary |
| [01 — Problem](docs/01-problem.md) | What each side can and cannot do, and why that decides everything |
| [02 — Architecture](docs/02-architecture.md) | Components, where the hub lives, the two open forks |
| [03 — Protocol](docs/03-protocol.md) | Envelope, the floor invariant, sessions, statuses |
| [04 — Transports](docs/04-transports.md) | Four ways to move a message, incl. Arena ↔ Arena |
| [05 — MCP](docs/05-mcp.md) | The two MCP directions, and what each one buys |
| [06 — Safety](docs/06-safety.md) | Autonomy levels, trust ladder, guardrails, failure modes |
| [07 — Roadmap](docs/07-roadmap.md) | S0→S4, spike list, what "done" means |
| [08 — FAQ](docs/08-faq.md) | Plain answers to the questions that keep coming up |
| [09 — Arena inside OC](docs/09-arena-inside-oc.md) | The chosen architecture, and the OpenChamber evidence for it |
| [10 — Prior art](docs/10-prior-art.md) | `arena.ai-desktop`, Arena's own wire, and the ToS question |
| [11 — Test plan](docs/11-test-plan.md) | The hands-on tests that gate the build |

---

## Prior art worth reading

- OpenChamber's extension SDK: `@openchamber/sdk`, plus `GUEST_SERVICES.md` in that
  package — the service/session-events/waits contract this design is built on.
- OC examples `session-events-log` and `wait-kit`: the two skeletons the bridge grows
  from.
- OC's notification channels (`provides: ["notifications"]`, Slack/Matrix): the same
  shape as the OC→Arena leg, already solved for outbound text.
