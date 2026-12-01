# 10 — Prior art: `arena.ai-desktop`, and the shape of Arena's wire

Someone has already built the thing we're circling, in Python: **`PlayzAe/arena.ai-desktop`**
(MIT, ~25 stars, v1.7.0, Windows). It is not our competitor and not our dependency — but it
is the single most useful document about Arena we have found, because it was written by
people who had to make it work.

> **First, a name collision.** `developers.arena.im` is a *different company*: live-blog
> comments and a chat SDK. Nothing to do with arena.ai. Ignore it.

## What it is

A desktop client that embeds the real arena.ai page in a WebView2 window and adds local
tooling around it:

```
pywebview window
  └── single-page UI ──► local Flask API + SSE
        ├── arena.ai "engine": a hidden WebView2 window, real account
        ├── native Arena Agent protocol (agentic, resumable)
        └── local tool loop + MCP connectors (client side)
```

Three modules matter to us:

| Module | What it reveals |
|---|---|
| `arena/engine.py` | The design we independently arrived at: keep a real signed-in window, send from *that page*, and **show the window to the human** when Arena raises a visible check. "Nothing here solves, mints or fakes a challenge." |
| `arena/contracts.py` | arena.ai's own endpoint paths, kept in one patchable file |
| `arena/native_agent.py` | Agent Mode is Trigger.dev AI Chat behind Arena's proxy; the stream is a typed record sequence (`text-delta`, `tool-input-*`, `finish`, `trigger:turn-complete`) |

## The endpoints it documents

Only what the web app itself sends — paths, field names, enum values. No bundle symbols.

```
/nextjs-api/stream/create-chat        agent chat, new session
/api/chat/trigger-session             session bootstrap
/api/chat/trigger-token               PAT for the ai-proxy data plane
/api/chat/{session_id}                read a session
/ai-proxy                             the agent data plane (bearer)
/nextjs-api/stream/create-evaluation  the compare/battle product
/api/evaluation/{id}, /api/history/unified, /api/me
/api/connectors, /api/connectors/status, /api/connectors/{slug}/link-token
/api/storage/generate-upload-url …
```

### Arena's connectors — confirmed from Arena's own announcement

Arena shipped **Connectors in Agent Mode** on 27 October 2026 (Arena's own post, plus press
coverage). The gallery in the composer is Arena's, not OpenChamber's — OpenChamber happens to
show a similar panel, which briefly muddied this.

- Chosen **below the input box**, OAuth per service, **toggled on per turn**.
- Free for logged-in users in Agent Mode; only the tools a task needs are loaded.
- The action sets that matter to us, as documented:

| Connector | Documented actions |
|---|---|
| **Notion** | **read *and write* pages and databases** |
| **GitHub** | attach a repo + branch, read the code, make commits, open a **pull request**, review diffs |
| Linear | find, create, update issues |
| Gmail | search, read, draft, send |
| Google Workspace | Calendar, Drive, Docs, Sheets, Slides |
| Vercel / Supabase / Dropbox | deploy, database ops, files |

**This settles the bus.** Arena Master can write into Notion, and can commit to a branch and
open a PR. Both are things we already read with our own credentials. No automation, no
pixels, no reCAPTCHA — the integration is the product feature.

Note the shape: GitHub is *repo → branch → commit → PR*, not "call the API". An arbitrary
`comment on issue #1` is outside that action set, which is the most likely reason a first
write test produced nothing. Test the documented actions, not imagined ones.

### The connectors gallery (seen 2026-11-28)

Arena's composer opens a **Connectors** sheet. Every entry is first-party OAuth — GitHub
("work with repos, issues, and pull requests", connected), Notion ("look up your documents",
connected), Drive, Docs, Sheets, Slides, Calendar, Gmail, Linear, Dropbox, Vercel, Supabase,
WordPress, Figma. No "custom server", no URL field among them.

That is a bigger deal than the endpoint list suggested: **Arena's agent can already read and
act on services we control, through Arena's own supported integrations.** It turns the
"bus" transport from a fallback into a live option, and it is the only channel in this whole
design that Arena itself endorses.

Two things jump out (both now confirmed — see below):

1. **`/api/connectors` plus `link-token`** — confirmed: it is the composer's Connectors
   sheet, all first-party, no custom entry visible. Direction 2 of the MCP question stays
   closed, but see the gallery section above: it does not need to reopen, because the
   connectors already give Arena a way to reach *us*.
2. **Agent Mode is an SSE stream of typed records**, not a DOM. `finish` and
   `trigger:turn-complete` exist as explicit events. That is the thing we could never get
   from a screenshot: a real turn-end signal instead of a heuristic.

## The three ways to talk to Arena — and the one this changes

| | How | Robustness | ToS posture |
|---|---|---|---|
| **1. Pixels** (our ADR-0004 plan) | Playwright clicks/types in the real composer, reads the DOM | Fragile: DOM churn, heuristic turn-end, streaming detection is guesswork | Most defensible: a browser doing browser things |
| **2. Wire** (their plan) | `fetch` from inside the page against the same endpoints the page calls, mint the reCAPTCHA v3 token, parse SSE | Strong: structured events, explicit completion | Explicitly "programmatic access" — the thing §5(vi) names |
| **3. Hybrid** | Act through the real UI; **observe** the stream the page already receives (CDP network events), or `GET /api/chat/{id}` after a UI-triggered send | Strong reading, defensible acting | Best available: we never issue our own agent request |

**Recommendation: build 3, keep 1 as the fallback inside it.** The page does the acting, so
reCAPTCHA and Cloudflare see what they always see. We get structure by observing, not by
asking. If observation fails on some future build, we degrade to reading text out of the
DOM — which is exactly option 1's code path, so it is not extra work, it is the floor.

What this kills, cheaply: spikes 1, 2 and 4 in [07 — Roadmap](07-roadmap.md) all exist
because we assumed we would have to infer "the turn ended" from pixels and timers. If we can
observe `finish`, they collapse into "does the event arrive". Spike 3 (composer insert)
stays, because insertion is still the part that acts.

## The part that has nothing to do with engineering

That repo's README argues at length that it is *not* violating Arena's Terms of Use, and the
argument is worth reading carefully because it is also about us. §5(vi) forbids accessing
the Services "through programmatic or automated means". Their defence is that the app merely
*renders* the page in a browser, that every request goes through the same web interface, and
that humans do all the checks and all the voting.

Our bridge is one step further along that line than they are: it types into Arena on your
behalf and reads the answers to feed another agent. That is not a bot scraping a leaderboard,
but it is not "you, browsing" either. Recorded plainly in
[06 — Safety](06-safety.md#terms-of-use); it is a choice for the owner of the account, not
something to discover later.

The three rules that follow, and that we should adopt regardless of which transport wins:

- **Never solve, mint or fake a challenge.** If Arena shows one, stop and hand the window to
  the human. (Their engine does exactly this.)
- **Never touch voting, the leaderboard, or anything that affects ranking.**
- **Stay under the same limits a human would hit** — the floor invariant and per-thread
  `arena_turns` budget already do this, and now they are also a compliance feature.

## The bus is not a hypothesis — it is what this project already runs on

Everything above describes a channel "we might build". A closer look at the workspace says we
are already standing on it. The session that produced this document is an **Arena Agent Mode
chat with the GitHub and Notion connectors attached**: it has been committing to a branch,
pushing, opening an issue and writing Notion pages all evening, and the human reads all of it
without a terminal.

That is the bus, in production, one participant deep. Nothing about it needed a browser, a
protocol, or a bot: an Arena agent read a repository and a Notion space, and wrote back into
both, using Arena's own per-turn connector toggles.

So the remaining work is **not transport, it is coordination**:

- a place to look (a file, an issue, a Notion page) — choose one, keep it boring;
- a convention for what a message looks like there (the envelope in
  [03 — Protocol](03-protocol.md), unchanged);
- something that *polls* and relays, so neither agent has to be re-prompted by hand — this is
  the only piece that does not exist yet, and it is a few hundred lines, not an extension;
- the floor, budgets and ledger — because two chatty agents sharing a repo will otherwise
  overwrite each other and burn turns.

The browser path in [09](09-arena-inside-oc.md) does not disappear; it answers a different
question — "how does a human watch and intervene in real time" — and stops being the way the
bridge *works*.

## Prior art #2: `arena-local-bridge` — the OC→Arena half, already built

Gandhara2077/arena-local-bridge (MIT, Node 20+, cross-platform, ~53 stars, active). It drives
**Arena Agent Mode** with Playwright and exposes a local **OpenAI-compatible** API:

```
GET  /health, /ready            account readiness
GET  /v1/models                 local model list
POST /v1/chat/completions       OpenAI-compatible chat
GET  /                          local operations UI
```

Default `127.0.0.1:20140`, bearer key, and — the part that matters — **explicit session
binding**: `x-codex-session-id: agent-01` keeps client conversation A attached to Arena
session A rather than silently switching underneath. Also: account pool, batch harvesting,
model identification, archival, and an optional local MCP tunnel so the Arena agent can touch
a local workspace.

Read against our design, it is not a competitor, it is **the outbound half**:

| Our need | Covered? |
|---|---|
| OC asks Arena Master | yes — plain HTTP, and OpenChamber already speaks OpenAI-compatible providers |
| Master ≠ Slave | yes — two session ids, explicit binding |
| Arena asks OC | **no** — a model endpoint is request/response; Arena cannot initiate |
| Receipts, floor, budgets | no — that stays ours |

Two caveats to hold onto. It logs in with your **email and password** (stored locally) rather
than a browser session you control, and it automates Arena through a real browser — the same
Terms-of-Use question as everything else here, plus an early-stage dependency on undocumented
runtime behaviour, as its own README says.

Its discussion thread carries one review comment that is worth more than most design documents,
because it lists precisely how a bridge like this fails: session binding must be **visible in
every response**; test a normal continuation, a **concurrent request on the same bound
session**, an **expired or logged-out upstream**, a **page change or interstitial**, a **tool
request the bridge cannot support**, and a **client retry after a timeout** — and each must
produce a *distinct, machine-readable* error or receipt rather than silently starting a fresh
conversation. Ours adopts that list verbatim; it is in
[03 — Protocol](03-protocol.md#failure-taxonomy).

### What the two prior-art projects change, together

- `arena.ai-desktop` says: a hidden signed-in browser is a workable engine, and Agent Mode is
  an event stream.
- `arena-local-bridge` says: that engine can be presented as an OpenAI-compatible endpoint
  with explicit session binding, and people already use it that way.
- Arena's own connectors say: Arena can write where we can read, without any of the above.

So the design splits cleanly, and each half now has a cheapest implementation:

**Outbound (OC → Arena):** call a local bridge — theirs, or our own 200 lines around the same
idea. No MCP server needed for the first version.
**Inbound (Arena → OC):** Arena writes to Notion or opens a PR; we poll. No browser needed.
**Watching:** the OpenChamber pane, later, for humans.

That is dramatically less to build than the provider-extension plan, and it fails soft: if the
browser half breaks, the connector half still carries messages.
