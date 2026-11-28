# ADR-0001 — The hub lives inside the OpenChamber extension

- **Status:** accepted
- **Date:** 2026-11-28
- **Context:** We need one component that holds the queue, floor state, policy, budgets
  and audit log for every thread. It must run whenever OpenChamber runs, without asking
  the user to install and supervise anything extra.

## Decision

The hub is the `contributes.service` Node process of an OpenChamber extension, bound to
`127.0.0.1:7788` with a bearer token. The browser extension is a thin client of it.

## Why

- OC already spawns, supervises, restarts and kills that process, and hands it a token.
  Zero install friction, no launchd/systemd unit, no second updater.
- It receives typed `sessionEvents` for free — `turn-finished` with the reply,
  `permission-asked`, `question-asked` — which is exactly a broker's inbox.
- It can call `sessions.*`, `waits`, and `setInstructions` without extra credentials.
- No tunnel, no relay, no public URL, no inbound from the internet.

## Consequences

- **Accepted:** the hub only exists while OC runs. Correct for this use case — with OC
  closed there is nothing to delegate to. The Arena side queues until it returns.
- **Accepted:** the hub is bound to one OC instance. Multi-instance is out of scope.
- **Accepted:** the process runs with the user's full access (no OS sandbox). The
  approval dialog says so; the extension must be one we wrote.
- **Implication:** if OC ever moves to a remote machine, the hub moves to the browser side
  and rides OC's Private Relay. Same protocol, different host — which is why the protocol
  never assumes loopback.

## Alternatives

- **Separate daemon** (Node + systemd/launchd): more portable, more install friction, and
  it would still need OC's API token, which the service gets for free.
- **Browser-only hub** (MV3 background worker): no install, but service workers sleep, no
  SSE, no persistence, and it can't receive OC events.
- **Hub in a Cloudflare Worker**: necessary only for multi-machine; adds auth, hosting and
  E2E encryption work for a feature we don't need yet.
