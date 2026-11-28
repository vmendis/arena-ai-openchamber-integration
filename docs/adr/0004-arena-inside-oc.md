# ADR-0004 — Arena lives inside OpenChamber (browser provider + shared surface)

- **Status:** accepted 2026-11-28, contingent on tests T1 and T2 in
  [docs/11-test-plan.md](../11-test-plan.md)
- **Supersedes:** the *ordering* in [ADR-0003](0003-arena-adapter-first.md), not its
  reasoning
- **Context:** The Arena side of the problem is "something must read a chat and type into
  it". ADR-0003 chose a Chrome/Edge extension on the real page. Two facts changed the
  picture: the user prefers Arena inside OpenChamber if Arena allows it, and OpenChamber's
  extension API turns out to support exactly that — `provides: ["browser"]` for a
  provider-owned browser, plus `surface: true` to show it in the rail panel with input
  handoff.

## Decision

Build one OpenChamber extension that owns the Arena pane:

1. `contributes.service` — the hub (queue, floor, budgets, policy, audit).
2. `provides: ["browser"]` — a Chromium we run (CDP/Playwright, persistent profile in the
   service data dir), answering the documented `browser.*` action set.
3. `surface: true` + a docked `panel` — the live Arena page in the rail panel, with user
   handoff and a "send to Arena" strip.
4. `sessionEvents` / `sessionControl` / `waits` / `instructions` — the OC half of the bridge.

No browser extension, no pasted token, no CORS, no `host_permissions`.

## Why

- **We own the browser**, so automation is `page.evaluate` rather than synthetic events in
  someone else's page.
- **Not an iframe**, so `X-Frame-Options` / `frame-consent` blocking is irrelevant.
- **One window**, one install, one approval dialog — the "integrated solution" that was
  asked for.
- **Multi-chat is native**: each Arena chat is a tab with a `tabId`, so Master + Slave is
  two endpoints behind one hub, not two extensions talking.
- **The OC agent gets a browser too**, so the bridge's own tooling is useful outside the
  bridge.

## Consequences

- **Accepted:** the provider contract is real work — the twelve actions, `tabId` targeting,
  45 s/20 s timeouts, 12 MB answer cap, 10-minute idle stop.
- **Accepted:** ~150 MB of Playwright Chromium to install, because a Firefox user has no
  Chrome to borrow.
- **Accepted:** the panel profile is ours, not the user's Firefox session. Log into Arena
  once, there.
- **Accepted:** screencast latency makes the picture good for reading and clicking, poor for
  typing. Compose in the docked panel, not in the picture.
- **Accepted:** with OC closed, there is no pane and no bridge. The runner-up (Firefox
  add-on) survives OC restarts; that is the price of integration.
- **Kept:** the four-function `ArenaAdapter` interface. The implementation changes from
  content script to CDP; the fallback add-on would implement the same four functions.

## Alternatives

- **Firefox add-on** (ADR-0003): still the right fallback if T1 fails on login, or if the
  user later wants Arena outside OpenChamber. Kept documented, not built first.
- **Built-in Browser Panel driven by the OC agent's own Web tool**: zero code, works today,
  but every action becomes an agent decision — no protocol, no receipts, no budgets.
- **Notion/Slack bus**: no browser at all; slowest, most durable, kept as the no-tab
  fallback.
