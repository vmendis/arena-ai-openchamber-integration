# 08 — FAQ

Short, plain answers. Longer reasoning is linked.

## What do I actually do, minute to minute?

With v1 at L2: you open an Arena chat, type "have OC add rate limiting to /login", and
watch. Arena writes a fenced `oc` block; the extension turns it into a card and posts it
to the hub; the hub starts an OC session in a worktree; OC works; `turn-finished` arrives;
the hub sends a 4k summary back; the extension types it into Arena and sends. You read the
result. You never paste anything.

## Why not just keep two tabs open and copy/paste?

Because the copy/paste is not the expensive part — the context loss is. OC never sees the
conversation that produced the brief, Arena never sees the diff that answered it, and
nothing records which task went to which session. The bridge is mostly a *ledger with
hands*, not a clipboard replacement.

## Can the browser extension do Arena chat ↔ Arena chat?

Yes, mechanically — content script in each tab, one background worker as router. It is
also the worst option available: every message in either direction costs a full Arena
turn, delivery dies with the tab, a send cannot be undone, and neither chat remembers it
is in a conversation. Keep the star: A→hub→B, and prefer A→hub→OC→B. Details and a table
in [Transports §Arena ↔ Arena](04-transports.md#arena--arena-specifically).

## Why a hub at all? Can't the two extensions just talk?

They can, and then you have two clients, two sets of budgets, two policies, no dedupe, no
ledger, and no single place to answer "who said what". The hub is deliberately dumb and
deliberately central. It also means the Arena adapter can be replaced without touching
anything that manages sessions.

## What's MCP got to do with it?

Two separate things, in opposite directions ([05 — MCP](05-mcp.md)):

1. **OC as MCP client** (we ship a local server): OC agents get `arena_ask`,
   `arena_result`, `arena_tell` as real tools. This is what makes peer mode work, and it's
   on the roadmap.
2. **Arena as MCP client** (we'd ship a remote server): Arena agents would get `oc_task`,
   `oc_status`, `oc_result` natively — no fences, no DOM, no protocol card. That would
   delete the most fragile half of the design.

But MCP is a *pull* mechanism: the Arena agent calls the tool during *its* turn. It does
not let OC wake an idle Arena chat. So even with remote MCP, unsolicited OC→Arena still
needs the adapter or the bus.

## So would a custom MCP server "solve" this project?

It would solve the leg that matters most and remove a lot of fragility, not the whole
thing. The hub, the floor, the budgets, the ledger and the OC session plumbing stay. And
it requires that Arena supports custom remote MCP connectors, needs a public URL, and
needs an auth story — three things the local design doesn't.

## Which Arena adapter — browser add-on or Arena inside OC?

**Arena inside OC** — decided 2026-11-28, see [09](09-arena-inside-oc.md) and
[ADR-0004](adr/0004-arena-inside-oc.md). OpenChamber lets an extension be the *browser
provider*: we run a Chromium, answer the agent's twelve `browser.*` actions, and show it in
the rail panel as a live picture with handoff. That means one window, our own login profile,
and real automation instead of a content script. Firefox stays your browser for everything
else. The add-on survives as the fallback if Arena refuses an automated Chromium.

## What did "cost has flipped sides" mean?

In a delegation-only design OC is the expensive half. In peer mode, every question OC asks
Arena is a **full Arena turn** — the scarce resource — while OC turns are comparatively
cheap. So budgets are counted in Arena turns, and the hub batches several OC questions
into one envelope. Full explanation in
[Fork 2](02-architecture.md#fork-2--cost-has-flipped-sides).

## How much will it cost to run?

One Arena turn plus one OC turn per hop, at L2. A three-hop task is ~3 Arena turns. The
hub's `arena_turns_left` is per thread and the panel shows it. S0 exists to measure this
before we guess further.

## What happens if I close the browser? Or OC?

- **Browser closed:** the Arena leg is dead. Envelopes queue in the extension; if a bus is
  configured, they go there instead (slower). Nothing is lost, nothing silently succeeds.
- **OC closed:** there's nothing to delegate to. The extension queues and says so.

## Will it break when Arena changes its UI?

Yes, eventually. That's why the adapter is four functions behind an interface, why the
panel screams when a send produces no receipt, and why the clipboard fallback exists. The
protocol and the hub don't care.

## Is automating the Arena UI allowed?

Unresolved, and honestly flagged. It's your own account and your own messages, but UI
automation is a grey area in most products' terms, and could break at any time. The L0
default keeps a human on the send button for anything you didn't literally type, which
also happens to be the safest shape. Check the terms before shipping anything that
auto-sends.

## Will it touch my repo without asking?

No auto-merge, no auto-push, no auto-deploy, ever. Destructive verbs are parked for a
human click at every autonomy level. Sessions are per-thread, in their own worktree, in
an allowlisted repo ([06 — Safety](06-safety.md)).

## Why can't Arena just be given a webhook?

Because there's nothing to give it to. An Arena chat only advances when a human turn is
sent; there is no inbound endpoint, and the agent's outbound network is allowlisted. The
chat UI is the API. That single fact is the whole project
([01 — Problem](01-problem.md)).

## Do we need an OC "extension", or is a script enough?

A script can't receive `sessionEvents`, can't use `waits`, and can't send prompts without
its own OpenCode client and credentials. The extension service gets all three, supervised,
with a revocable grant. It's less work than it looks.

## What's the smallest thing that's already useful?

S0 (Notion bus + scheduled task). It's an afternoon, needs no code, and will tell you
whether the whole idea is worth building. If you only do one thing, do that.
