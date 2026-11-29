# 07 — Roadmap

Ordered so that the riskiest assumption dies first, and so that each step is useful on
its own even if the next one never happens.

| Step | What | Effort | Proves | Ships? |
|---|---|---|---|---|
| **S0** | Notion "Agent Bus" DB + an OC scheduled task that polls it every 2 min + a protocol card the Arena agent reads. No code. | an afternoon | the envelope, real latency per hop, real cost per round trip | yes — usable fallback |
| **S1** | Browser extension, **read-only**: parse the thread, detect turn end, render `oc` cards in a side panel, POST envelopes to a local echo server. Never types. | ~1 day | DOM stability, turn-end detection, that fences survive streaming | internal |
| **S2** | Add injection behind a click, plus the send receipt. Card → send; reply → draft. | 1–2 days | composer insertion, send-button gating, recovery from a failed send | yes — L0 erases copy/paste |
| **S3** | OC extension: service + `sessionEvents` + `sessionControl` + `waits` + panel + hub + **floor** + policy + audit. Kill the echo server. Arena→OC at L1. | ~1 week | one direction, end to end, with a transcript you trust | yes — L1 |
| **S3.5** | Peer mode: local MCP server (`arena_ask` / `arena_result` / `arena_tell`), batched asks, question registry, floor handoff on `blocked`. | ~3 days | OC asking Arena mid-turn; the 90 s-then-`waits` pattern | yes — L2 |
| **S4** | Trust ladder to L3, multi-endpoint (N chats / N sessions), Notion ledger for when no tab is open, `@` rows + `/arena` slash command, sidebar marks. | after | daily-driver ergonomics | yes — L3 optional |

## Spikes (each ≤ 2 h, each a yes/no answer)

Run these **before** writing anything durable. They are ordered by how much they'd hurt
to learn late.

| # | Question | Pass criteria | Gate for |
|---|---|---|---|
| 1 | Does a fenced `oc` block survive streaming and re-render intact? | JSON extracts byte-identical from the finished DOM | S1 |
| 2 | Can `detectTurnEnd` be reliable without a timer guess? | 20/20 turns detected, 0 false positives, on a long and a short reply | S1 |
| 3 | Can text be inserted into the composer and sent programmatically, and can we keep the draft if we choose not to? | text lands, send fires, draft preserved on abort | S2 |
| 4 | Is there a receipt after send? | user bubble + streaming detected within 3 s, 10/10 | S2 |
| 5 | Can a service `sessions.start` + `sessions.send` and read the reply via `sessionEvents` without racing `turn-finished`? | reply captured exactly once, no duplicates on redelivery | S3 |
| 6 | Does `waits` wake end-to-end with a 5-minute wait? | session resumes once, with the summary | S3.5 |
| 7 | Does a local MCP server survive a 60 s blocked call inside an OC turn? | tool returns a value, turn continues | S3.5 |
| 8 | Does Arena support a **custom remote MCP connector**? | **answered no** (2026-11-28, settings sidebar: New Chat, Leaderboard, Search, Status, Report Bugs, Changelog, Help, Careers, FAQ — no integrations, connectors, API keys or webhooks) | remote-MCP plan dropped; browser automation is the only channel |
| 9 | Does `fetch_page` reach an arbitrary public host? | **answered yes** (2026-11-28, `example.com` fetched from an agent session) — GET only, platform tool not sandbox egress | transport C exists as a fallback read channel |

Spike 8 is answered, so spikes 1–4 are now the critical path — and they moved: they used to be
questions about a content script in the user's browser, and they are now `page.evaluate` calls
in a Chromium we own (see [09](09-arena-inside-oc.md)). Spikes 3 and 4 — composer insert and
receipt — are the first thing the provider spike should prove, because they are the two steps
that cannot be undone if they go wrong.

## What each step teaches

- **S0** answers with numbers: minutes per hop, tokens per hop, how often you actually
  need a round trip in a day. Everything after this is sized against those numbers.
- **S1** answers whether the Arena side is buildable at all. If the fence is mangled or
  turn-end is undetectable, the whole browser-adapter branch is dead and the project
  becomes "MCP + bus", which is a much smaller project.
- **S2** makes the tool useful at L0 and produces the first honest "is this faster than
  copy/paste" answer.
- **S3** is the first version worth leaving running.
- **S3.5** is the first version that deserves the word "peer".

## Not in scope (deliberately)

- Auto-merging, auto-pushing, auto-deploying. Never.
- Chat-to-chat gossip topologies (see [Transports](04-transports.md#arena--arena-specifically)).
- A hosted multi-user service. This is one person, one machine.
- Reimplementing OC's multi-run/fusion. Better to call them than to copy them.
- Voice, mobile, and team features until L2 has run for a few weeks.

## Definition of done, v1

> With OC open and one Arena tab on screen, I paste nothing and press Enter nothing for
> a small task: I say "have OC add rate limiting to /login" in Arena, and two minutes
> later the Arena chat contains a summary plus a commit SHA, the OC session shows the
> tests it ran, and the panel shows one thread, three hops, zero redactions and no
> approvals waiting.
