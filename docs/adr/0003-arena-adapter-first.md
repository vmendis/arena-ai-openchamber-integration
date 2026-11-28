# ADR-0003 — Browser extension as the first Arena adapter

- **Status:** superseded on 2026-11-28 by [ADR-0004](0004-arena-inside-oc.md) — kept for
  the reasoning, not the order. The four-function adapter interface it defines still stands.
- **Context:** We need something that can read an Arena chat and type into it. Two
  candidates: a Chrome/Edge extension on the real page, or arena.ai loaded inside OC
  desktop's built-in browser, driven through the extension API's `browser` role.

## Decision

Build the **browser extension** first, behind a four-function `ArenaAdapter` interface:

```
detectTurnEnd(chat) → envelope | null
readThread(chat, since) → messages
renderCard(envelope, state) → void
deliver(envelope) → receipt | failure
```

Treat the embedded-pane implementation as a second implementation of those same four
functions, not as a different architecture.

## Why

- **Real session.** It uses the Arena login you already have. Nothing to re-authenticate,
  no second cookie jar, no "why am I logged out in this pane".
- **Independent lifecycle.** It survives OC restarts, and it can drive several chats at
  once without OC knowing or caring.
- **Right tool for the job.** Typing into a page is what content scripts are for; the
  `browser` role is a much heavier permission for a narrower win.
- **Failure isolation.** When Arena changes its markup, a browser extension breaks in a
  browser. When it breaks inside OC, it looks like OC broke.
- **Cheapest to throw away.** If remote MCP turns out to be supported, the adapter is the
  component we delete — so it should be the one with the least invested in it.

## Consequences

- **Accepted:** a second app, a second icon, and a scary-looking permission list (mitigate:
  `host_permissions` limited to `https://arena.ai/*` and `http://127.0.0.1:7788/*`,
  readable source).
- **Accepted:** DOM fragility is now a first-class risk, with receipts, self-checks and a
  clipboard fallback as the answer.
- **Deferred:** the "one window" experience. If it turns out to matter more than expected,
  the interface above makes the switch a contained project rather than a rewrite.

## Alternatives

- **Embedded pane first:** better ergonomics if it works, but a second login, a lifecycle
  tie to OC, and a much harder thing to debug.
- **`provides: ["browser"]` server-side browser:** most powerful of the three and the most
  automated-feeling; keep it for the case where the human isn't at the keyboard.
- **Both at once:** how this project dies.
