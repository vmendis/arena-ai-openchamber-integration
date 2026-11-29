# 09 — Arena inside OpenChamber (the new primary path)

**Verdict: yes, OpenChamber allows it — properly, not as a hack. And it is a better
architecture than the browser extension.** One OpenChamber extension owns the Arena pane,
the browser, the hub, and the automation, in one process, in one window.

This document is the research behind that. Everything below is quoted or paraphrased from
OpenChamber's own docs (`packages/docs/content/docs/desktop-browser.mdx`) and the extension
SDK contract (`packages/sdk/GUEST_SERVICES.md`), verified 2026-11-28.

---

## What OpenChamber actually offers

### 1. The Browser Panel is a real browser, not an iframe

- Opens any page next to the chat; on desktop "it is a real browser: your logins persist,
  hot reload works, and developer tools are one click away."
- Chromium's own DevTools attach to it — so it is a `WebContentsView`-class surface, not a
  cross-origin iframe. **That means `X-Frame-Options` and `frame-ancestors` do not apply.**
  A site that refuses to be embedded in an iframe still loads in this panel.
- "Clear cookies" and "Clear cached data" apply to the panel alone, which implies a
  persistent profile of its own. Log in once, stay logged in.
- Camera, microphone and location are refused in the panel. Irrelevant for us.

### 2. The agent can already drive it — twelve actions

`openchamber_web` gives agents: `open`, `snapshot` (page text + interactive elements with
selectors + console problems), `click` (by selector or visible text), `type` (with
`submit`), `select`, `scroll`, `back`/`forward`, `inspect` (computed styles + bounds),
`capture` (screenshot into `.openchamber/screenshots/`), `resize`, `close`.

Two limits that matter:

- "The agent cannot run arbitrary code in the page." No `page.evaluate`. The agent works
  through the twelve actions only.
- Pages the *agent* opens use a separate profile without your logins, unless **Agent tabs
  use my logins** is on. Pages *you* open keep your logins.

### 3. An extension can replace the desktop app as the browser provider

This is the load-bearing finding. `provides: ["browser"]`:

- The extension "runs its own browser on the OpenChamber server and answers the same
  actions" — the agent sees one tool either way, and the user picks the provider in
  Settings → General → OpenChamber Tools → Browser provider.
- Wire: `POST /browser-control` on the service loopback with the same bearer token, one
  request per action, host-validated parameters, `ok/data` or `ok/error`.
- Timeouts: `browser.open` 45 s, other actions 20 s; answers up to 12 MB (enough for a
  screenshot). Idle stop after 10 minutes without an action.
- Default is "act on the tab the user sees"; `browser.open` without `tabId` opens a
  *background* tab and returns its id, "so the agent never replaces the user's page".
  Providers can list multiple tabs in a snapshot and target them by `tabId`.
- `examples/browser-provider-stub` is a checked-in stub that answers every action with an
  in-memory page. The dropdown, routing and idle stop can be seen working before writing a
  real provider.

### 4. A service can show the live picture in the panel, with handoff

`surface: true`:

- "A surface lets a person watch what an agent is working in and step in for a manual step…
  a service that drives a browser, a simulator, or a desktop app can show one."
- The host draws it in the extension's rail panel as a canvas, streams frames
  (`GET /surface/frame`, JPEG/PNG, up to 8 MB), replays pointer/wheel/key/paste events back
  into the service, and arbitrates control: nobody / agent (30 s hold after each action) /
  user. "Hand back to agent" button when the user holds it.
- A docked panel page can sit on one edge (`panel.dock`, `panel.size`) for an address bar,
  tab strip, or a "send to Arena" box — that page talks to the service through
  `host.serviceRequest` while the picture stays with the host.

---

## Why this beats the browser extension

| | Firefox add-on (old plan) | Arena inside OC (this plan) |
|---|---|---|
| Login | your Firefox session | profile owned by the service; log in once |
| JS in page | content script (CSP may restrict, DOM can be re-rendered at will) | full `page.evaluate` via CDP — we own the browser |
| Embedding blocked? | n/a | no: real Chromium, not an iframe |
| Second app / second icon | yes | no — one window |
| Browser engine | whatever Firefox supports (MV3 event pages, not service workers) | Chromium, same as OC |
| Multi-chat (Master + Slave) | tab juggling in your browser | tabs in a browser we own, addressable by `tabId` |
| Permissions | scary WebExtension list | one OC extension approval dialog |
| Survives OC restart | yes | no — but with OC closed there is no OC agent anyway |
| Automation surface | DOM + content-script limits | CDP: DOM, network, console, screenshots, input injection |
| Who else benefits | nobody | the OC agent also gets a browser it can drive |

The decisive one is line four. A content script is a guest in someone else's page; a
browser provider **is** the page's browser. Streaming detection, composer injection and
receipt checks all become ordinary Playwright work instead of a fight with synthetic
events.

## Why Firefox stops being a blocker

You use Firefox. That mattered only because the adapter was going to be an add-on. Under
this design the Arena browser is Chromium **inside OpenChamber**, so Firefox is untouched —
it's still your browser for everything else. A Firefox add-on survives only as a fallback
(§Fallbacks), and if we ever build it, it's a WebExtension with `browser.*` and an event
page, not a Chrome port.

## The three-way workflow, for free

OC ↔ Arena Master ↔ Arena Slave is now just **three endpoints in one hub**, two of them tabs
in the same browser we own:

```
        ┌──────────────── OpenChamber ────────────────┐
        │  bridge extension                           │
        │   hub ── floor / budget / ledger / policy   │
        │    │                                        │
        │    ├── OC session(s)   (sessionControl)     │
        │    ├── tab 1 · Arena Master  (CDP)          │
        │    └── tab 2 · Arena Slave   (CDP)          │
        │   surface: the Master tab, visible, handoff │
        └─────────────────────────────────────────────┘
```

No extension-to-extension gymnastics, no tab races, no cross-window messaging. The hub
routes Master→Slave the same way it routes Master→OC, with the same floor rule and the same
budgets. The only thing that stays expensive is the thing that is genuinely expensive: each
delivery into an Arena chat is a full Arena turn.

## What it costs

- **Real work:** implement the provider subset we need against the documented wire
  (open / snapshot / click / type / scroll / capture / close + `tabId` handling), on top of
  Playwright or raw CDP. The stub is the starting skeleton.
- **A browser to ship:** Playwright's Chromium (~150 MB) installed under the extension's
  service data dir, since a Firefox user probably has no Chrome to borrow. One-time.
- **Frame latency:** the surface is a screencast, fine for reading, poor for typing into.
  Design consequence: **read and click in the picture, compose in the docked panel.**
- **Profile ownership:** log into Arena once inside that profile. It persists across OC
  restarts and updates; it is not your Firefox session.
- **Lifecycle:** provider stops after 10 min idle, restarts on the next action. Hub state is
  in its data dir, so a cold start must reconcile "what was in flight".

## What is still unknown — and only you can test it

I can read OpenChamber's code and docs; I cannot see Arena's login flow, bot posture, or
settings from here. Three unknowns, in order of how much they'd hurt:

1. **Does Arena log in inside an automated Chromium?** Email/password and magic-link are
   usually fine. Google SSO inside a Playwright profile sometimes trips "this browser or app
   may not be secure". If Arena is Google-SSO-only, this path gets a real dent.
2. **Does Arena's bot protection tolerate CDP-driven Chromium?** Cloudflare-style challenges
   can appear on first load or on send.
3. **Does the chat page behave in a ~600 px pane?** Layout, composer, streaming indicators.

The cheap answer to all three is Test T1 in [11 — Test plan](11-test-plan.md): put arena.ai
in OC's built-in Browser Panel today, log in, and have the OC agent snapshot it. That costs
zero code and tells us whether the premise survives contact with the real product.

## Fallbacks, in order

1. **Our own provider + surface** (this document). Primary.
2. ~~**Built-in panel driven by the OC agent's own Web tool.**~~ **Struck out after T1b:**
   the tool reads the app's own DOM instead of the page's, so it cannot see Arena at all,
   and a `type` + `submit` through it risks writing into the OC chat. Only revisited if
   OpenChamber fixes the read target.
3. **Firefox add-on** (ADR-0003's plan). Only if you decide you want Arena *outside*
   OpenChamber after all, or if T1 fails on login.
4. **Notion / Slack bus.** No browser at all. Slowest, most durable, and the only one that
   works with no tab open.

## Consequences for the rest of the design

- The `ArenaAdapter` four-function interface (ADR-0003) **stays** — it is now implemented
  over CDP instead of a content script, and the fallback add-on would implement the same
  four functions. Good interface, new implementation.
- The hub no longer needs a fixed loopback port for a *browser* to connect out to; the
  browser is a child of the hub. Simpler: no token to paste, no CORS, no `host_permissions`.
- ADR-0001 (hub in the OC service) is unchanged and now even more obviously right.
- ADR-0004 records this decision. ADR-0003 is superseded on ordering, not on reasoning.

## First field result — T1, 2026-11-28

Arena does load in the panel (title resolved, no bot wall, no "unsupported browser"). Two
facts came out of the first run that change the *reason* for this architecture, even though
they leave the conclusion intact.

**1. The panel is scoped to an OC chat, not to the app.** Log in on chat A, open chat B, and
you are logged out — each session gets its own cookie jar.

That kills the built-in panel as the hub's browser. A hub that routes between Master and
Slave can't live inside one chat's pane; the moment a second session needs the same Arena
account, the login is gone. It also means every chat pays the login cost again.

It does **not** touch the provider plan, and in fact sharpens it: the service process owns
its Chromium, so the profile belongs to the bridge, not to whichever chat happens to be
open. One login, all sessions, all tabs, survives restarts. The per-chat pane becomes what
it should have been all along — the *viewer* for the surface, not the browser of record.

**2. The agent's tab is a third profile.** `browser.open` opens a background tab in a
profile without the user's logins unless *agent tabs use my logins* is switched on. So
`snapshot` on the Arena URL returned an unauthenticated shell: an "Expand sidebar" button
and a hidden file input, nothing else. Worth remembering as a general OC behaviour, not just
an Arena one: **the agent does not automatically see what you see.**

**3. T1b: the agent reads its own app, not the page — even logged in.** With *agent tabs use
my logins* switched on, `snapshot` on the Arena URL returned **OpenChamber's own chat UI**:
"Open sidebar", "Create pull request", "Open diff with 1,733 additions", "Remove
image-1.png", "Send message", "Model (disabled)". Those are elements of the very
conversation the agent was running in — while title and URL were Arena's. Same
`maxScrollY: 0` shell as before.

So the failure is not authentication and not Arena. The tool is reading a different
document from the one whose tab it reports: title/URL come from the tab object, the DOM
comes from somewhere else. That is a *correctness* bug from our point of view, and a
dangerous one: a `type` + `submit` through this path could have posted the bridge's message
into your OC chat instead of Arena. We are not building a protocol on it.

Consequences:

- **Fallback 2 (built-in panel as stopgap) is struck out** until OC fixes the read target.
  Not "too blunt" — untrustworthy.
- **The provider path is not merely nicer, it is the only one that gives us an unambiguous
  page handle.** Our Playwright client has a `Page` object, not a guess.
- New requirement for our own provider, learned the hard way: **never act without an
  explicit `tabId`**, and echo the resolved title+URL back in the receipt so a mis-targeted
  action is visible in the ledger rather than silent.

**4. T1c: same on a visible tab.** Navigating the panel to Arena ourselves and asking for a
snapshot *without* opening anything returned OC's chat UI again — down to quoting a line of
the conversation as a "text field", and listing "Create pull request", "Reload", "Remove
image-1.png". So it is not a background-tab quirk. **In this build the built-in browser tool
reads the host app's document, always.** Treat the panel as a viewer, never as an
automation target.

**What the same runs accidentally proved, and it is important:** Arena accepted a *fresh,
isolated, empty* Chromium profile inside OC — a full login, a normal chat, no Cloudflare
challenge, no bot wall, no "unsupported browser". The per-chat cookie jar is exactly the
cold profile our provider would start from. That is the single strongest signal that a
Playwright-owned Chromium will be let in.

**5. A better channel may exist, and it is not the DOM.** Prior art (see
[10](10-prior-art.md)) documents arena.ai's own chat endpoints and shows that Agent Mode is
a typed SSE stream with explicit `finish` / `turn-complete` events. That means the adapter
can *observe* the answer instead of scraping it — and the three unreliable spikes (fence
survival, turn-end heuristics, post-send receipt) mostly collapse into "does the event
arrive". The recommended shape is therefore **act through the real UI, observe the stream
the page already receives**: the page keeps doing what it always does, and we get structure
by watching rather than by asking. **Also confirmed on the settings screen:** *Browser provider* is a real dropdown, currently
showing only `OpenChamber Web` (greyed, because it is the only entry). The extension point
we need is sitting in the UI waiting for a second provider to exist.
