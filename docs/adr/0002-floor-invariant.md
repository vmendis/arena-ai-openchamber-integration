# ADR-0002 — Exactly one floor holder per thread

- **Status:** accepted
- **Date:** 2026-11-28
- **Context:** Both sides can initiate (decided: peers, not a delegation pipe). An Arena
  turn cannot be yielded from outside, and an OC agent blocked inside a tool call cannot
  bail either. Two initiators plus two non-yielding turns produces deadlock, ping-pong and
  split brain.

## Decision

Every envelope carries `floor` and `holds_until`. The hub refuses sends from the side that
does not hold the floor — refuse, do not queue. The floor is released only by
`status: done | blocked | handoff`, or by expiry, after which the hub warns the *holder*.

A side may **ask** while not holding the floor, but may not **act** on the answer until it
holds it.

## Why

- Kills ping-pong: a held floor cannot be re-grabbed, so two polite agents can't refine
  forever at one paid Arena turn per hop.
- Kills split brain: never two open questions on one thread, so no answer is married to a
  stale premise.
- Turns deadlock into a *detectable* state: if the holder is blocked on a question it
  asked, that's a contradiction the hub can see rather than a hang the human discovers 20
  minutes later.

## Consequences

- A round trip now needs an explicit handoff, which costs a field in the envelope and a
  little discipline in the protocol card.
- Long OC jobs must either hold the floor (blocking Arena) or release it explicitly. The
  `waits` primitive makes "release and be woken" cheap, so this pushes the design in the
  right direction anyway.
- Errors are visible: a refused send shows in the panel instead of vanishing.

## Alternatives

- **No rule, rely on prompt discipline:** tried in every multi-agent toy project; fails
  under load and costs real money when it does.
- **Timeout-based mutual exclusion only:** turns a deadlock into a slow deadlock.
- **Queue instead of refuse:** hides the bug and guarantees late, stale work.
