# 11 — Test plan

Six tests, **issued one per chat message** (rule below). Each says exactly what to paste
back. T1 and T2 decide whether the whole "Arena inside OpenChamber" plan survives;
everything after is refinement.

Record results in the Notion **Spikes & Tests** database as they land, or just reply in
chat — I'll transcribe.

---

## T1 — Does Arena even work inside OpenChamber's Browser Panel? (zero code, 5 min)

**Why:** proves the premise. A real Chromium webview should not be blocked by
`X-Frame-Options`, and the panel keeps its own profile — but Arena's login and bot posture
are unknown to me. If this fails, we fall back to the Firefox add-on and none of the rest
matters.

**Do:**

1. Open OpenChamber desktop. Header → the globe button → Browser Panel.
2. Navigate to `https://arena.ai` and log in the way you normally do.
3. Start (or reuse) any chat so a conversation with a composer is on screen.
4. In an OC chat, ask: *"Use the browser tool to snapshot the page. Tell me the title, and
   list the interactive elements you can see."*
5. Also try: *"capture a screenshot of the page."*

**Paste back:**

- Did Arena load at all, and did login succeed? (Email/password, magic link, or Google SSO?)
- What did `snapshot` return — page title plus a few element labels? Or an error?
- Any Cloudflare / "browser not supported" / captcha wall?
- Did the chat layout survive in a narrow panel?

**Pass looks like:** Arena loads, you're logged in, `snapshot` returns the conversation text
and a composer element.

**Result 2026-11-28 — partial pass, two new facts.**

- Arena **loads**. Title came back `Arena | Benchmark & Compare the Best AI Models`. No
  Cloudflare challenge, no "browser not supported", no captcha. The biggest risk in the
  document is dead.
- **Login is per OC chat.** Logging in on chat A does not log you in on chat B; the pane is
  session-scoped, with its own cookie jar per chat session.
- **The agent's own tab is a different profile again.** `browser.open` without a `tabId`
  opens a *background* tab, and agent tabs use a separate profile unless "agent tabs use my
  logins" is enabled — so `snapshot` saw the unauthenticated shell.
- **Worse than unauthenticated:** `inspect` returned *OpenChamber's own chat DOM* (600 px,
  the conversation text) while the tab's title was arena.ai's. Either the agent is reading
  the panel's wrapper rather than the page, or the shell-only page confused it. Unresolved;
  T1b settles it.

---

## T1b — Can the agent see the page *you* are logged into? (2 min)

**Why:** two things are wrong at once — the agent's tab has no login, and it reported OC's
own DOM as the page body. Everything about the built-in path depends on which of those is
the real problem.

**Do:** Settings → General → OpenChamber Tools → switch on the option that lets **agent tabs
use your logins** (wording may differ slightly). Then, in the *same* OC chat where you are
logged into Arena, ask the agent to open that chat's URL and snapshot it.

**Pass looks like:** `snapshot` returns Arena's conversation — message text, the composer —
not "Expand sidebar".

**Result 2026-11-28 — fail, and worse than "no login".** With the toggle on, `snapshot` of
the Arena URL returned **OC's own chat UI**: "Open sidebar", "Create pull request", "Open
diff with 1,733 additions", "Remove image-1.png", "Send message", "Model (disabled)" — the
elements of the conversation the agent was running in — while the tab's title and URL were
Arena's. Reading target is wrong, not credentials.

**Safe conclusion:** do not let an agent `type` + `submit` through the built-in tool. It may
be typing into the OC chat.

**Still unknown:** whether the visible-tab case differs from the background-tab case
(→ T1c).

**T1c result 2026-11-28 — fail, same shape.** Panel navigated to Arena by hand, snapshot
requested on the existing tab, no new tab: still OC's chat UI, this time quoting a line of
the conversation as a "text field". Not a background-tab quirk. The built-in tool reads the
host app's document, period.

**Silver lining:** Arena logged in happily inside OC's *empty, isolated* Chromium profile,
with no bot wall. A cold profile is what our provider will use, so this is the best possible
evidence that our own Chromium will be accepted.

---

## T2 — Can the agent *write* into an Arena chat? (zero code, 5 min)

**Why:** this is the outbound leg of the whole bridge. If `browser.type` + `click` can put a
message into a chat and get an answer, then the bridge is a plumbing exercise. If it can't,
the protocol changes.

**Do:**

1. With the Arena chat in the panel, ask OC: *"Find the message composer in the browser
   panel and type exactly: T2 probe — reply with the single word ACK. Then submit it."*
2. Let it try. It may need one or two corrections from you.

**Paste back:**

- Did the text land in the composer? Did it send?
- Did Arena answer?
- Did OC need to invent selectors, or did `snapshot` give it something usable?
- Anything about the composer that looked like it would be hard to automate (e.g. it eats
  Enter, or the send button stays disabled).

**Pass looks like:** the message appears in Arena as a normal user turn and a reply streams
back, with no manual typing from you.

---

## T3 — Does a fenced `oc` block survive? (1 min)

**Why:** the Arena-side "tool call" is syntax. If the chat mangles fences, the protocol
needs a different carrier.

**Do:**

1. In Arena, ask any agent: *"Show me a JSON code block in a fenced code block, nothing
   else."*
2. Have OC snapshot the page (or just look at it).

**Paste back:** does the raw text contain the fence and the JSON, or has it been
re-rendered into a prettified widget that loses the source?

---

## T4 — Two Arena chats at once (Master + Slave) (3 min)

**Why:** your workflow is OC ↔ Master ↔ Slave. I need to know whether two Arena chats can
live side by side and stay separately addressable.

**Do:**

1. Open two Arena chats in the panel (two tabs, if the panel has them; otherwise two
   windows, or re-open the same panel with a different chat).
2. Ask OC: *"List the tabs you can see in the browser panel, with titles and URLs."*
3. Ask it to snapshot only the second tab.

**Paste back:** how many tabs it saw, whether titles/URLs came through, whether it could
target one specifically.

---

## T5 — Arena's settings: is there any API surface at all? (3 min)

**Why:** my call on MCP depends on this. A custom remote MCP connector would let Arena call
OC natively; a generic webhook would at least be a channel. If neither exists, the answer is
"local MCP for OC, browser for Arena" and we stop looking.

**Do:** open Arena's settings / integrations / connectors page. Look for:

- "Add MCP server", "Custom connector", "Remote MCP", "Developer", "API keys"
- A webhook, HTTP request, or "HTTP" tool among the connectors
- Anything that lets a tool call *out* to a URL

**Paste back:** a screenshot or a plain list of what's there. This is the one place where
your eyes beat my research.

---

## T6 — Does Arena have a connectors menu? (1 min)

**Why:** Arena has a `/api/connectors` endpoint with link tokens, and the settings sidebar
showed nothing. If connectors exist, Arena can reach services we control *using Arena's own
supported integrations* — a channel that needs no automation at all.

**Do:** in an Arena chat, open the composer's attach / "+" / plug button, and also the
account menu. Look for Connectors / Tools / Integrations / Apps.

**Result 2026-11-28 — yes: a Connectors gallery, first-party only.** The composer's
Connectors sheet lists GitHub (connected), Notion (connected), Drive, Docs, Sheets, Slides,
Calendar, Gmail, Linear, Dropbox, Vercel, Supabase, WordPress, Figma — all OAuth, no custom
server, no URL field. **This is the finding that matters**: Arena's agent can already reach
Notion and GitHub through Arena's own supported integrations, so the shared-document bus is
live today and needs no automation of Arena at all.

**Result 2026-11-28 — no API surface (settings).** The settings sidebar contains: New Chat, Leaderboard,
Search, Status, Report Bugs, Product Changelog, Help Center, Careers, FAQ. No integrations,
no connectors, no MCP, no API keys, no webhooks. **Arena cannot call out to us**, so the
browser is the only channel in that direction, and the local MCP server is for the OC side
only. (If a per-account settings page exists behind the logo, it is not in this sidebar.)

---

## T6 — Does the panel keep the login? (2 min)

**Why:** decides whether the provider's profile can hold a long-lived Arena session, or
whether we should reuse the desktop app's panel profile instead.

**Do:** quit OpenChamber completely, reopen it, open the Browser Panel, go back to arena.ai.

**Paste back:** still logged in, or logged out? (Also: did the page remember which chat you
were in?)

---

## Rule for this project: one test per message

Tests are issued **one at a time**. The agent gives one test, waits for the result, then
gives the next. No batched lists in chat, no "while you're in there also try…" — the point
is a clean, scrollable history where each result sits next to the question that produced
it. (This file can still list them all; the *chat* carries one.)

**Rename: done.** Repo is `arena-ai-openchamber-integration` as of 2026-11-28, remote and
push path verified (`110fea1` pushed after the switch).

## Order to run them in

`T1 → T1b → T1c → T5 → T2 (needs the provider) → T4 → T3 → T6`

T1 and T2 are the go/no-go. T5 is free information that could still surprise us. T4, T3 and
T6 are details we can absorb later. One per message, in that order.

---

## T9 — Can Arena *write* through a connector? (documented action, not an imagined one)

**Why:** the bus only works if Arena can put something where we can read it. Arena's GitHub
connector is documented as repo → branch → commit → **pull request**, so that is the shape to
test — not "comment on an issue", which is outside its action set.

**Do:** in an Arena Agent Mode chat with the GitHub connector enabled, attach
`vmendis/arena-ai-openchamber-integration`, then send:

> Add a file called ARENA-ACK.md at the root containing the single line: ACK from Arena. Open a pull request for it.

**Pass:** a PR appears in the repo. Nobody has to transcribe anything — the PR is the proof.
