# 04 — Transports

Four ways to get a message across. They are not equally good, and only two are
candidates for v1.

| # | Transport | Arena → OC | OC → Arena | Latency | Robustness | Setup | Verdict |
|---|---|---|---|---|---|---|---|
| A | **Shared bus** (Notion DB / Slack channel) via connectors on both sides | connector write | OC service polls the API | 5 s – 2 min | high — both sides officially supported | none (existing apps) | Do first; also the fallback when no tab is open |
| B | **Browser extension + local hub** | content script parses the reply, POSTs to hub | content script types + sends, then verifies a receipt | 1–5 s | medium — DOM/React churn | one extension | The product |
| C | **Public tunnel + pull** (`fetch_page`) | still needs A or B | Arena agent GETs the answer over HTTPS | seconds | low–medium | tunnel, exposure | Experiment only |
| D | **Sandbox bridge port** | extension POSTs to the preview URL | same channel | fast | low — per-chat, ephemeral | none | Only if B's DOM work becomes unbearable |

B and A are complementary, not rivals: B is fast and rich, A is durable and works when
no tab is open (and is the only realistic route to a chat that isn't on screen).

## A — Shared bus (Notion, Slack)

Arena has a Notion connector; OC has a Notion integration (MCP) and, more usefully, a
scheduled task runner. So:

- Arena agent writes a row: `Name`, `Status=queued`, `Envelope` (JSON in a code block),
  `Thread`.
- An OC scheduled task runs every 2 minutes: query `Status=queued`, take one, do the
  work, write `Status=done`, `Summary`, `Refs`, and append the result to the row's page.
- Arena agent (or you) reads the row back.

No code, no extension, no ports. This is step **S0** in the roadmap and it exists to
measure the two numbers that decide everything else: real latency per hop, and real cost
per round trip.

Limits: latency is bounded by the poll interval; the polling task burns a small amount of
tokens per run; Notion blocks are a poor chat transcript (2 000 chars per rich-text item);
and the Arena side still needs a turn to read the answer.

Slack is a better bus than Notion the moment you turn it on: real-time events, threads,
and a natural place for a human to read the conversation. It needs a Socket Mode app token
for the OC side (no public URL), which is more setup than Notion's one-click MCP.

## B — Browser extension + local hub  *(demoted to fallback, 2026-11-28)*

Was the product; now the fallback. The primary path is Arena inside OpenChamber's own
browser, driven by an extension that is the browser provider — see
[09 — Arena inside OC](09-arena-inside-oc.md). This section survives because the fallback
is still the right answer if Arena refuses an automated Chromium (tests T1/T2), and because
the four-function adapter interface it defines survives the change of implementation.

If we do build it, it is a **Firefox WebExtension** (`browser.*`, MV3 event page rather than
a service worker), not a Chrome port:

- Content script on `arena.ai` reads the thread, finds `oc` fences, watches for the turn
  to finish, and renders cards.
- Background service worker talks to `127.0.0.1:7788` (the hub) with a bearer token.
- Sending = focus the composer, insert text, click send, then **verify a receipt**: a
  user bubble appeared and an assistant response started streaming.

The adapter is deliberately thin, and behind an interface with four functions:

```
detectTurnEnd(chat) → envelope | null
readThread(chat, since) → messages
renderCard(envelope, state) → void
deliver(envelope) → receipt | failure
```

Everything fragile lives in those four functions, and nothing else in the system imports
them. That is what makes "replace it in a day" true rather than aspirational.

Known hazards, all real:

- Union/React composers need `beforeinput`/`execCommand('insertText')`, not `value =`.
- Streaming completion is not the same as "text stopped changing" — require composer idle
  *and* send button enabled for N ms, plus a stable hash of the last message.
- A send cannot be undone. Pre-send checks and a post-send receipt are mandatory.

## C — Public tunnel + pull (experiment)

Arena agents can `fetch_page` a URL. OC can start a Cloudflare quick tunnel. So the *read*
leg can be headless: OC publishes the result at `https://<tunnel>/r/<token>`; the Arena
agent fetches it and gets the answer as text.

Attractive because it removes DOM work from the read path. Useless on its own because the
*write* leg still needs A or B. Also: `fetch_page` may be blocked, cached, rate-limited,
or rewrote to markdown in ways that mangle an envelope; the tunnel leaks a URL that
answers questions about your work; and fetched content is an injection surface in the
other direction.

**Tested 2026-11-28 — yes, it does.** From an agent session, `fetch_page` on a host outside
the sandbox's allowlist (`example.com`) returned the page content. So the read leg is real,
not hypothetical. What it is *not*:

- It's a **platform tool**, not sandbox egress — plain `curl` from the sandbox is still
  blocked, so this channel only exists for agents that have `fetch_page` in that
  conversation.
- **GET only.** OC can publish; Arena can read. Nothing can be POSTed back.
- The page is **re-rendered to markdown**, so an envelope must survive being flattened
  (put it in a fenced block, accept that formatting is approximate).

Verdict: a real fallback read channel. Worth maybe 50 lines later; not worth building now.

## D — Sandbox bridge port

An Arena chat's sandbox can serve a port, and your browser can reach it via the preview
URL while a process runs. In principle the extension could POST envelopes straight into
the chat's sandbox and the agent could read them from a file at the start of its turn.

Why it isn't the plan: the sandbox is per-chat and ephemeral, the port only lives while a
process runs, the agent still needs a *turn* to notice anything, and it adds a whole
runtime to debug. Keep it as the escape hatch if DOM injection turns out to be impossible.

## Arena ↔ Arena, specifically

Can the same extension relay between two Arena chats? **Yes, mechanically** — and it is
the least attractive thing in this document.

How it would work:

1. Both tabs are open. One content script per tab, one background worker as router.
2. Chat A's agent emits an `oc`-style fence addressed to chat B.
3. The worker finds B's tab, injects the message as a user turn, sends it.
4. The worker watches B's DOM for its turn to finish, extracts the reply, and injects it
   into A as a user turn.
5. Repeat until a hop budget stops it.

Why it's a bad default:

| Problem | Consequence |
|---|---|
| A chat advances only on a user turn | Every message in *either* direction is a full Arena turn. Two chats talking is the most expensive topology possible |
| No tab, no delivery | Close the tab and the endpoint disappears mid-thread. No queue, no retry, no "delivered" |
| Send cannot be undone | A race between two streaming turns produces duplicated turns and burned credits, with no rollback |
| No identity or memory | Neither chat knows it's in a conversation unless re-taught. Every attach costs a turn |
| Two DOM adapters, both fragile | The failure mode is silent: a half-sent message looks like a slow agent |

**Recommendation (revised 2026-11-28):** still keep the star — but the tab-race problem
largely evaporates, because in the chosen architecture the hub *owns the browser*. Two Arena
chats are two tabs with a `tabId`, in one Chromium, driven by one process. There is no
cross-window messaging, no extension-to-extension handoff, and no "which tab is the user
looking at" race: the hub addresses each tab directly.

So `A → hub → B` is not a workaround, it is the normal path, and it keeps the floor
invariant, the hop budget, dedup and the ledger.

**Your Master/Slave workflow is therefore first-class**, not a special case:

```
OC  <──>  hub  <──>  tab 1 · Arena Master
                     tab 2 · Arena Slave
```

- Master delegates to the Slave when the envelope says `to: {kind: "arena", endpoint:
  "slave"}`.
- Master delegates to OC when it says `to: {kind: "oc", project: …}`.
- The floor is per **thread**, and a Master↔Slave exchange is its own thread — OC is not
  dragged into a conversation it has nothing to add to.
- Slave can escalate to OC. The hub routes both, and the panel shows which thread is on
  which tab.

Two things do not change: every delivery into either Arena chat costs a **full Arena
turn**, and the send still cannot be undone. A three-way workflow with two chatty peers
will eat a plan limit faster than anything else in this design — hence `arena_turns_left`
per thread, and batching on every leg.

## D — Shared document bus  *(promoted 2026-11-28)*

Notion or Slack, written by both sides, read by both sides. Previously "the fallback for
when no tab is open". It is now more than that, because Arena's own **Connectors** sheet
offers Notion and GitHub — first-party, OAuth, supported by Arena, no automation of their UI
at all:

| Path | Arena reads | Arena writes | We read | We write |
|---|---|---|---|---|
| Notion connector | yes ("look up your documents") | unknown, likely read-only | yes (official API) | yes |
| GitHub connector | yes (repos, issues, PRs) | likely yes — issues, PRs, commits | yes | yes |

So the bus can be **an issue per thread, or a file per channel**, with Arena Master
commenting through its GitHub connector and the hub writing with the same API. No pixels, no
probing, no ToS argument — Arena is using the feature it shipped for this purpose.

What it costs: latency is a *poll*, not an event (seconds to minutes depending on how often
either side looks), every delivery is still a full Arena turn, and the protocol becomes
"instructions in a fixed place" rather than an injected message. What it buys: the only
channel here that is unambiguously allowed, plus an audit trail a human can read without
opening anything.

**This is now the recommended default for anything asynchronous — and the recommended
transport for the L2 phase overall**, with the browser path used for the interactive case
where a human is watching. It also degrades beautifully: if the browser dies, the bus is
still there.

## Choosing at runtime

The hub picks per envelope, not per install:

```
if (adapterAttached(chat) && autonomy >= L1) → B
else if (busConfigured)                      → A
else                                         → queue + notify human
```

So the browser being closed degrades the bridge instead of breaking it.
