# 03 — Protocol

One JSON object crosses the bridge. Everything else — retries, ordering, budgets,
auditing, who may speak — is derived from it.

## Envelope, request direction

```json
{
  "v": 1,
  "id": "br_01J9X8K2",
  "thread": "auth-refactor",
  "root": "br_01J9X8K2",
  "depth": 0,
  "floor": "arena",
  "from": { "kind": "arena", "chat": "chat_8f2", "msg": "msg_31" },
  "to":   { "kind": "oc", "project": "billing-api", "session": null, "worktree": true },
  "intent": "task",
  "autonomy": "ask",
  "brief": "Add rate limiting to /login. 5/min per IP, 429 with Retry-After.",
  "acceptance": ["tests pass", "no change to public API"],
  "refs": [{ "label": "log", "path": "tmp/login.log" }],
  "reply": { "want": true, "max_chars": 4000, "shape": "summary+refs" },
  "budget": { "hops_left": 3, "arena_turns_left": 8, "deadline_s": 1800 },
  "sig": "hmac…"
}
```

`intent` ∈ `task | question | review | artifact | status`.

## Envelope, response direction

```json
{
  "v": 1,
  "id": "br_01J9X8K2:r1",
  "thread": "auth-refactor",
  "root": "br_01J9X8K2",
  "depth": 1,
  "floor": "arena",
  "from": { "kind": "oc", "session": "ses_7c" },
  "status": "done",
  "summary": "Added middleware + tests. 429 with Retry-After; window is per-IP.",
  "refs": [
    { "label": "commit", "sha": "a1b2c3d" },
    { "label": "PR", "url": "https://github.com/acme/billing-api/pull/412" }
  ],
  "questions": [],
  "cost": { "turns": 4, "tokens_in": 0, "tokens_out": 0 }
}
```

`status` ∈ `done | blocked | needs_permission | needs_answer | failed | handoff`.

`blocked | needs_permission | needs_answer` is what makes the bridge feel alive: OC stops,
asks, and the peer (or you, in the panel) answers, and the session resumes. OC already
emits events for all three.

## Rules that matter more than the schema

1. **Arena sees summaries and refs, never transcripts.** OC's reply (up to 64k) stays
   local. What crosses is ≤ 4k of prose plus pointers. Expansion is on demand:
   `intent: "artifact"`.
2. **`id` is the idempotency key.** `sessionEvents` is at-least-once; the hub dedupes
   before it touches a session or a composer. A redelivered `turn-finished` must never
   produce a second Arena send.
3. **The hub enforces `hops_left`, never the models.** At zero the thread freezes and
   reports to the human, verbatim.
4. **`brief` must stand alone.** The OC agent has the repo; it does not have the Arena
   conversation. Anything it needs is in `brief`, in `refs`, or in the repo. This is
   where agent-to-agent bridges usually rot.
5. **`sig`** is an HMAC over the canonical body with the hub's thread key. It exists to
   stop a stale or forged envelope being replayed, not to stop a determined attacker.

## The floor invariant

> **Exactly one side holds the floor per thread.** Sends from the side that does not
> hold it are rejected — refused, not queued — and the refusal is visible in the panel.
> The floor is released only by `status: done | blocked | handoff`, or by expiry.

Why it exists, in three failure modes it removes:

| Failure | Without the invariant | With it |
|---|---|---|
| **Deadlock** — Arena asks OC, OC asks Arena, both wait, neither can yield (an Arena turn runs to completion; a blocked OC tool call can't bail) | hangs until deadline | contradiction detected; escalated with both states |
| **Ping-pong** — two polite agents refining forever, each hop a paid Arena turn | burns the plan limit | a held floor can't be re-grabbed |
| **Split brain** — two open questions, answers crossing, each side acting on a stale premise | silent wrong work | never two open questions |

Mechanically: `floor` + `holds_until` on the envelope. On expiry the hub pings *the
holder* ("you have held the floor for 4 minutes — wrap up or release"), not the waiter.

The rule has one deliberate asymmetry: **you may ask while not holding the floor, but
you may not act on the answer until you hold it.** A baton, not a conversation.

## Question registry

Per thread: `{ id, asked_by, about, ttl, state }`. A reply must match an open question
`id`; unmatched replies are logged and dropped. This is what prevents an old answer from
being married to a new question.

## Depth and root

Every envelope carries `root` (the first envelope of the thread) and `depth` (hops from
it). `depth > 3` refuses new questions and forces a summary back to the human. The root
is also the unit of budgeting: one task, one budget.

## Batching

The hub holds queued OC questions for `batch_window_s` (default 20 s, configurable) and
sends one envelope:

```json
{ "intent": "question", "questions": [{ "id": "q1", "q": "…" }, { "id": "q2", "q": "…" }] }
```

and expects `{ "answers": { "q1": "…", "q2": "…" } }`. Three questions, one Arena turn.

## Sessions

- One OC session per **thread**, named `arena/<thread>`, created on first task. With
  `worktree: true`, in its own worktree.
- Sessions are the blast-radius boundary. Never reuse a session the human happens to
  have open.
- `contributes.instructions` carries a terse **protocol card** into every bridged
  session (≤ 4 096 chars):

```
You are one half of a two-agent collaboration with an external planner.
- Reply in the envelope format below. No prose outside it.
- Do not ask the human. Ask the peer, in the same envelope, with intent "question".
- If you cannot continue: status "blocked", with what you need.
- Never send raw file contents, .env values, or full logs. Summaries and refs only.
- Your turn will be resumed; you may end it while waiting.
```

## Long jobs

An OC agent should not hold a turn open waiting for Arena. Pattern:

1. `arena_ask(wait_s: 60)` → `pending` if Arena is slow.
2. `waits.start` with a 10-minute check.
3. End the turn.
4. Hub wakes the session when the reply lands, with a ≤ 2 000-char summary.

This is the difference between "the bridge works" and "the bridge makes OC feel broken".

## Arena's tool syntax

An Arena agent has no tool registry we can register into, so its tool call *is* the
message:

````
```oc
{ "intent": "question", "to": { "project": "billing-api" }, "brief": "…", "wait": true }
```
````

The adapter renders that fence as a card with a state machine
(`queued → running → done / blocked / failed`) and a result block underneath, and keeps
a compact result card in the transcript after the turn ends.

Consequences to accept:

- The Arena agent must be **taught the syntax** — the protocol card, pasted as the first
  user turn of a chat (the adapter can do it on attach).
- The instruction must survive streaming and re-rendering intact. Spike S1 proves this.
- If the fence is mangled, the adapter falls back to "clipboard + human paste", and the
  panel says so loudly.

## Failure taxonomy

Borrowed from a review of a comparable bridge, and adopted because every item is a way a
bridge silently lies to its caller. Each must produce a **distinct, machine-readable** error
or receipt — never a quietly fresh conversation.

| Situation | Required behaviour |
|---|---|
| Session binding | The bound endpoint/session id appears in every response, not just the first |
| Concurrent request on one bound session | Refuse with `busy`, keep the floor |
| Upstream logged out / expired | `auth_lost`; stop; ask the human; never retry with fresh state |
| Upstream page changed or interstitial | `upstream_changed` with a screenshot reference; fail closed |
| Request needs a tool the bridge cannot support | `unsupported_tool`; do not improvise |
| Client retry after timeout | Idempotency key; return the original receipt, do not re-send |
| Anything ambiguous | `blocked`, with what a human must do |

Two rules on top: the bridge **fails closed** (an unknown state is never treated as success),
and the upstream dependency is documented as an **operational constraint** — if Arena's
behaviour or terms change, the bridge says so plainly instead of degrading into wrong answers.
