# <img src="docs/screenshots/app-icon.png?v=0.21.0" width="40" alt="" align="top"> cc-usage-stats

[![CI](https://github.com/dmytro-vovk/cc-usage-stats/actions/workflows/ci.yml/badge.svg)](https://github.com/dmytro-vovk/cc-usage-stats/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Latest release](https://img.shields.io/github/v/release/dmytro-vovk/cc-usage-stats)](https://github.com/dmytro-vovk/cc-usage-stats/releases/latest)
[![macOS 13+](https://img.shields.io/badge/macOS-13%2B-lightgrey)](#install)

macOS menubar app that shows your Claude.ai 5-hour and 7-day rate-limit
usage — the same numbers Claude Desktop's **Settings → Usage** screen
displays. Live-updates regardless of whether you use Claude via the
desktop app, the web, or the CLI. Connect your account (optional) to
also see the per-model weekly window (e.g. the premium-model weekly
cap) — the same meter Claude Code's own `/usage` panel shows — right
here in the menubar, without opening Claude Code.

Optionally tracks **OpenAI Codex** rate limits too — read from the Codex
CLI's local session logs, with opt-in live polling through the Codex CLI — and
**Gemini** quota from Google's Antigravity CLI, so you can balance work
between the quotas. See [Codex usage](#codex-usage) and
[Gemini usage](#gemini-usage).

## What you see

### Menubar

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/what-you-see-dark.png?v=0.21.0">
  <img alt="the app icon beside the menubar pill in six states: 42% green; 78% orange with an incident badge; 5-hour 88% │ 7-day 91%; Claude 93% │ Codex 61%; a 1:47:12 countdown at the cap with a needs-permission badge; and a weekly-only 64% with a working-session badge" src="docs/screenshots/what-you-see-light.png?v=0.21.0" width="700">
</picture>

- A gauge icon + percentage rendered on a colour-shifted pill — the
  pill background follows an OKLab gradient (flat green ≤50%, blending
  through orange to red at 100%), with the icon+text inverted (white in
  light mode, dark in dark mode) for high contrast against any menubar
  background. With **Colour by pace** on (Settings → Alerts), colour
  follows [burn rate](#colour-by-pace) instead.
- The pill can split into up to three colour-coded segments — 5h
  session, 7d window, and (once connected) the busiest per-model
  weekly window — each joining only when it's both **above 80% and ≥
  the 5-hour fraction**, so you see whichever window is critical at a
  glance: `5h`, `5h│7d`, `5h│model`, or `5h│7d│model`. Below that
  threshold for every other window the menubar stays as a slim single
  5h pill.
- **No 5-hour limit** (verified Ultra accounts, since 2026-10-30): the
  weekly window leads the pill instead — `7d`, or `7d│model` when the
  busiest per-model window is above 80% and ≥ the weekly fraction — and
  at 100% it counts down to the weekly reset.
- At 100% (5h) the percentage swaps to a live `H:MM:SS` countdown to
  the window reset (single pill again — the countdown is the headline).
- **Usage credits:** while credits are on and not used up, a capped band
  (5h, 7d or a per-model window) shows the money left of the monthly
  credit limit instead — e.g. `$37.60`, coloured by how much of the
  limit is spent. With unlimited credits it shows the amount spent in
  grey. Once credits run out, the band goes back to the countdown / 100%.
- A severity-tinted SF Symbol appended to the right when
  status.claude.com reports a non-operational state, so you see an
  outage without opening the dropdown. Closing the outage banner in the
  dropdown hides this badge too.
- A red `⚠︎` triangle (in place of the gauge) when there is nothing left
  to poll with: no token set, the token rejected, or a connected
  account's session expired with no pasted token behind it.
- With [session tracking](#running-sessions) on, a session icon right of
  the pill shows the most severe status among your active Claude Code
  sessions — error (red ×) › needs permission (orange hand) › question
  (orange ?) › working (blue bolt) › compacting — or a grey "zzz" when none
  is active.
- With [Codex tracking](#codex-usage) on, **Settings → General → Menu-bar
  pill shows** picks **Claude** (the pill above, the default), **Codex**
  (one band with a `terminal` icon and the highest Codex window %), or
  **Both** (a Codex band appended to the Claude pill). In **Both**, a
  Claude token problem still shows as the warning triangle alone.
- With [Gemini tracking](#gemini-usage) on, **Add a Gemini band** (same
  setting) appends a `sparkle` band with the fullest Gemini limit's
  % to whichever pill you picked. With **Claude**, it is left out while
  Claude has a token problem or no reading yet, so the triangle stays
  visible; with **Both**, a Claude token problem shows the triangle alone,
  as for Codex; with **Codex**, it sits after the Codex band.

### Dropdown

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/dropdown-dark.png?v=0.23.0">
  <img alt="dropdown panel" src="docs/screenshots/dropdown-light.png?v=0.23.0" width="280">
</picture>

- **Resizable width**: drag either side edge of the panel (280–720 pt,
  320 by default; remembered across opens and launches). From about 550 pt the content reflows into two
  columns — Claude beside Codex and Gemini, or with both tracked agents off, the 5-hour
  window beside the weekly ones (one column when the account has no
  5-hour limit) — and session titles get the extra room.
  Height still follows the content.
- A **Claude** header with the ↻ refresh button (⌘R) right-aligned;
  hovering it shows "Last updated Xs ago".
- 5-hour and 7-day windows (no 5-hour row for an account without a
  5-hour limit): title + bold gradient-coloured percentage
  and a tinted progress bar. Hover a row for its reset time (`Resets in
  …`, plus `· forecast 100% in Nm` for the 5-hour window when the trend
  caps before reset) — kept out of the panel to keep it compact.
- On the 7-day bar and each per-model weekly bar, a **pace tick** marks
  how much of the week has elapsed — usage left of it is on track. When
  usage runs ahead of the tick, the part of the bar past it turns red and
  a caption shows `capacity at Fri 14:00` (or `capacity today at
  18:30`): when the limit runs out at the week's average rate so far.
  The red segment and caption are held back for the first 24 hours of a
  window, when one burst would extrapolate to a false alarm. (With
  **Colour by pace** on, the bar's own colour carries that verdict and the
  segment past the tick isn't repainted red.)
- Under the 7-day bar, once an account is connected, where that week's
  usage came from — e.g. **"Claude Code 93% · Chats 7%"** (surfaces at
  0% are omitted). From the usage endpoint's `seven_day_breakdown`; like
  the per-model rows, it disappears if the app falls back to the
  response-header path, which cannot see it.
- One row per per-model weekly window, once an account is connected —
  same percentage/bar/caption treatment as 5h and 7d, without the
  sparkline. The row title comes from the model name the API reports
  for your account (e.g. a Fable-scoped limit renders as "Fable
  weekly"), so a renamed or new model shows up with no app update
  needed. These rows exist only while a source that can actually
  see them is reporting: the set is replaced wholesale on every scoped
  poll, and cleared entirely by any poll from the header path.
- While usage credits are on, a **Usage credits** row closes the Claude
  section: money left of the monthly limit (`$37.60 left`) with a bar
  of credits spent and `$12.40 of $50 used · resets Dec 1`, or — with
  unlimited credits — `$12.40 spent` and `Unlimited · resets Dec 1`.
  From the usage endpoint's `extra_usage`; like the per-model rows, it
  disappears if the app falls back to the response-header path.
- Without a connected account, a **"Connect your account to see
  per-model weekly usage."** row with a **Connect Claude account**
  button prompts you instead; see
  [Connect Claude account](#connect-claude-account). If an account was
  connected and Claude has since refused its session, the row reads
  **"Claude account connection expired. Reconnect to see per-model
  weekly usage."** with a **Reconnect Claude account** button, and the
  app keeps running on the pasted token behind it.
- For the 5-hour row, a **filled-area sparkline** of the last samples
  with a dashed forecast line following a linear regression of the
  recent trend (to 100% if it caps before reset, else to the projected
  value at reset). Drawn to scale: the X axis spans the
  full 5-hour window (window start → reset) and the Y axis is a fixed
  0–100%, so a 50% session fills half the chart's height. The line
  always starts at the window's left edge at 0%: solid when the first
  recorded sample is still 0%, dashed up to the first sample when the app
  joined the window already in use (the path between wasn't observed). The
  row's tooltip adds `· forecast 100% in Nm` when the slope predicts a
  cap before reset. Dashed vertical gridlines mark each elapsed hour of
  the session (1h–4h, at 20/40/60/80% of the width).
- For an account with no 5-hour limit (there is no 5-hour row then), the
  **7-day row gets the sparkline** instead: the same filled-area chart
  drawn to scale, with the X axis spanning the whole weekly window (window
  start → reset), a fixed 0–100% Y axis, and a dashed vertical gridline at
  each day boundary. It is built from one sample every five minutes, and
  the line starts at the window's left edge the same way — dashed up to
  the first sample when the app started recording partway through the
  week. There is no forecast line on it: the weekly row's pace tick and
  `capacity at …` caption already say where the week is heading.
- Auth / connectivity / outage rows when relevant
  (`Token rejected`, `Claude account connection expired` with a
  **Reconnect** button, `Offline`, `No subscription rate-limit data`,
  the status.claude.com banner). The status banner has a **×** that
  hides it, and the menu bar badge, for that outage while it lasts: a new
  incident, or the same one clearing and coming back, shows it again
  (with no incident attached, a change of severity or summary does).
  The dismissal survives a relaunch. At most one of these shows at a time —
  the reconnect *prompt* above is suppressed whenever one of these is
  up, so the panel never offers an optional upgrade and reports a hard
  failure in the same breath.
- **Update available: vX.Y.Z** — a link to the download page at
  [ccusagestats.app](https://ccusagestats.app/),
  shown when a newer release is out, which is also announced with a
  macOS notification (see [Update check](#update-check)). Beside the
  version at the bottom, a green check means GitHub confirmed this build
  is current, an orange arrow that a newer release is out, and a spinner
  that a check is running.
- With [Codex tracking](#codex-usage) on, a **Codex** section: one bar
  per Codex window (labelled from its length — "5-hour", "Weekly"), and
  the plan and reading age in the header (`prolite · 2m ago`; hover for
  the source: `session log`, `app-server`, or `live` for the endpoint
  fallback). Reset times are row tooltips, as
  for Claude.
- With [Gemini tracking](#gemini-usage) on, a **Gemini** section below
  it: one bar per limit, named by group and window ("Gemini Models ·
  5-hour", "Gemini Models · Weekly"; 5-hour first within each group),
  with the even-pace mark on weekly ones and the reading age in the
  header. If the last read failed, why is shown in red under the bars.
- At the very top, your *active* Claude Code (and, opt-in, Codex) sessions — a status icon, the
  title and the time since their last event (hover for the status in
  words and the folder). Click one to open it. Hidden when nothing is
  active. See [Running sessions](#running-sessions).
- The **No token set** / **Token rejected** rows offer the one-click
  Keychain import plus **Set a token…**, which opens Settings on the
  Accounts tab.
- Footer: **⚙ Settings…** (⌘,) + version label (opens [ccusagestats.app](https://ccusagestats.app/)) + **Quit**. All settings
  live in the [Settings window](#settings-window); the dropdown shows
  data only.

### Notification sounds

Every event has its own picker (defaults shown); selection previews the
sound, and **None** silences that one event.

- **Warnings** — one rule per window kind: **5-hour session**, **Weekly**
  (the 7-day window) and **Per-model weekly** (e.g. Fable weekly), each
  with its own on/off and **Warn at** percentage, sharing the **Warning
  sound** (default **Tink**). The 5-hour rule keeps any threshold set
  before per-window rules existed; the other two start off.
- **Limit reached** — fired when any Claude window first reaches 100%.
  Default: **Bottle**.
- **Reset sound** — **Announce resets** picks when it plays: **Every
  5-hour reset** (the default, and the old behaviour), **Windows that ran
  low** (any Claude window that sounded a warning or hit its limit —
  including one already past its threshold when the app launched), or
  **Both**. An account with no 5-hour limit has no 5-hour reset to
  announce, so there the default behaves as **Windows that ran low**. A reset is `resets_at` moving forward by more than 10 minutes;
  smaller moves are the API's sub-second jitter, not a new window. A
  window unseen for over a day past its reset (say, a per-model window
  hidden while only a pasted token worked) resumes without a belated
  reset sound. Default: **Hero**.
- **Outage detected** — fired once on the operational → outage
  transition reported by status.claude.com. Default: **Sosumi**.

Each threshold sounds **once per window**: a reading that dips under it
and climbs back stays quiet until the window resets. Thresholds fire on
the rising edge only, so launching the app above one is silent.
Reconnecting or changing the token starts over, and readings from before
the change never count.

With Codex tracking on, warnings and **Limit reached** also fire for Codex
windows — the 5-hour rule for its 5-hour window, the weekly rule for its
weekly one (same sounds). Resets stay Claude-only: a Codex reset is only
noticed when the next Codex session writes a log line, so a sound would
arrive at an arbitrary later time. Gemini limits (with Gemini
tracking on) follow the same rules by length — 5-hour or weekly — once
per window. Usage never falls within a window, so a Gemini limit whose
usage drops (a plan change renews the quota early) counts as a new
window and its warnings can sound again.

### Colour by pace

Off by default (Settings → Alerts → **Colours**). Instead of the absolute
percentage, a window between 50% and 90% used is coloured by its **burn
rate**: used % ÷ elapsed % of the window, where 1× runs out exactly at the
reset. At or above **Warn above** (1.5× by default, 1.1–3.0×) it turns
orange; below, green. A fast week warns early (60% two days in is 2.1×),
and a window that is high only because it is nearly over doesn't (82% with
half a day left is under 1×). Under 50% stays green, and from 90% — or for
a reading whose window has already reset — the colour follows usage
alone. Applies to the dropdown bars, every menubar band, and Codex and
Gemini windows; the gauge needle always shows the absolute level.

### Settings window

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/settings-general-dark.png?v=0.24.0">
  <img alt="Settings — General tab" src="docs/screenshots/settings-general-light.png?v=0.24.0" width="460">
</picture>
&nbsp;
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/settings-accounts-dark.png?v=0.22.1">
  <img alt="Settings — Accounts tab" src="docs/screenshots/settings-accounts-light.png?v=0.22.1" width="460">
</picture>
&nbsp;
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/settings-alerts-dark.png?v=0.22.1">
  <img alt="Settings — Alerts tab" src="docs/screenshots/settings-alerts-light.png?v=0.22.1" width="460">
</picture>

**⚙ Settings…** (⌘,) in the dropdown footer opens one window with three
toolbar tabs:

- **General** — Launch at login; Menu-bar pill shows Claude / Codex /
  Both, and **Add a Gemini band** while Gemini tracking is on; Show active Claude Code sessions (with the hook status); Show
  active Codex sessions (hook status and whether Codex trusts them); Show
  active Gemini sessions (hook status); Usage
  MCP server for Claude Code / Codex (see [Usage MCP server](#usage-mcp-server));
  Check for updates (status, **Check now**, and a **Download from
  ccusagestats.app** link when a newer release is out — see
  [Update check](#update-check)).
- **Accounts** — *Claude*: connection status, **Connect / Reconnect
  account** (browser OAuth, see below), **Set / Change token…** (the
  paste sheet, see below). *Codex*: **Track Codex usage**, the sessions
  folder, plan, last seen, and the opt-in **Live polling** toggle.
  *Gemini*: **Track Gemini usage**, last read, the last error, and
  **Read now**.
- **Alerts** — *Warnings*: per-window rules for **5-hour session**,
  **Weekly** and **Per-model weekly** (on/off + 1–99%) and the warning
  sound. *Resets*: **Announce resets** and the reset sound. *Colours*:
  **Colour by pace** and its **Warn above** burn rate. *Sounds*: **Limit
  reached** and **Outage detected** (14 system sounds + **None** for every
  picker). Picking previews the sound. See [Notification
  sounds](#notification-sounds) and [Colour by pace](#colour-by-pace).

Settings keep the same stored values as before the window existed;
nothing is migrated.

### Running sessions

Lists every *active* Claude Code session — desktop-app and terminal
alike — with what it's doing right now. Sessions that are done or idle are
left out, and the section disappears when nothing is active:

| Status | Means |
|---|---|
| **Needs permission** | Waiting for you to approve a tool (sorted to the top) |
| **Waiting for input** | Claude asked you a question — `AskUserQuestion`, an MCP server's input prompt, or a reply that ends on a decision for you ("Shall I apply these changes?") (sorted to the top) |
| **Error** | The last turn failed; hover for why — usage limit reached (with when it resets, from the app's own usage data), can't reach Claude, sign-in or account problem — and Claude Code's message (sorted to the top) |
| **Working** / **Compacting** | Busy. A compaction Claude Code runs on an idle session in the background doesn't count (a `/compact` you type there does), and a Compacting that lasts 10 minutes is treated as Done |
| **In background (N)** | The reply ended, but N background tasks (shell commands, subagents, monitors, workflows) are still running and will wake the session. Dev servers, `--watch` runs and `tail -f`-style followers don't count: they never finish on their own |
| *Done* (hidden) | The turn finished; nothing is being asked |
| *Idle* (hidden) | Started, no prompt yet |

They're listed at the very top of the dropdown, without a heading. Each row
is a status icon, the title and the time since the session's last event;
hover it for the status in words and the folder. A title too long for the
row fades out at the edge (no ellipsis) and scrolls sideways while hovered. While the pointer is over the list it
holds still — rows keep updating in place and timers keep running, a new
session joins at the bottom, and nothing is removed or reordered until the
pointer leaves, so the row you're aiming at doesn't move. The menu-bar icon
next to the pill shows the most severe active status (Error › Needs
permission › Waiting for input › Working › Compacting › In background), or a grey "zzz"
when nothing is active.

Click a row to open it: a desktop-app session opens in the Claude app at
that exact conversation; a terminal session brings its terminal app
forward. Desktop sessions show their title; terminal ones show their
folder.

How it works: the app installs a small hook script
(`~/Library/Application Support/cc-usage-stats/hooks/session-hook.sh`) and
registers it in `~/.claude/settings.json` for the session events
(SessionStart, UserPromptSubmit, Pre/PostToolUse, PermissionRequest,
Notification, Stop, StopFailure, PreCompact, PostCompact, SessionEnd). On each event the
script records that session's latest state in
`~/Library/Application Support/cc-usage-stats/sessions/`; the app lists the
sessions whose `claude` process is still alive and deletes the rest. The
script is bash with builtins only, keeps just a few fields (never your
prompts or tool output) and always exits 0, so it can't block or alter a
session. When a turn ends it also keeps the last few hundred characters of
Claude's reply (to spot a closing question), the list of background tasks
still running (with their command lines) and, after a failure, the error
type and message. Claude's "still waiting for your input" reminder a minute
after a turn is ignored, so it can't turn those states back into Done. A
reply longer than ~250 KB is past what the script reads; that turn shows
as Done.

At every launch the app checks the hooks are in place and repairs them if
not. Your other hooks are kept; a one-time backup
(`settings.json.cc-usage-stats.bak`) is saved before the first change, and
a symlinked `settings.json` is written through, not replaced. Turn it off
in **Settings → General → Show active Claude Code sessions**, which also
removes the hooks. Sessions that were already running when the hooks were
added may not show up until they're restarted. A permission prompt shows
**Needs permission** until the approved tool finishes — no hook fires on
the approval itself.

#### Codex sessions

Optional, off by default: **Settings → General → Show active Codex
sessions**. Codex sessions — the CLI, the desktop app, `codex exec`, Codex
run as an MCP server by Claude — then join the same list with a small
**Codex** badge after the title (the tooltip starts with "Codex ·"). They
show Needs permission, Waiting for input (a reply ending on a question for
you), Working and Compacting as above; Codex reports no failures or
background tasks, so a Codex row is never Error or In background. Rows show
the thread's name when it has one, else the folder. Codex's own background
work (its memories agent, which runs inside `~/.codex`) isn't listed. Clicking works as for
Claude: a Codex run inside a Claude desktop session opens that session;
otherwise the hosting app (Codex app, terminal) comes forward.

The app registers a copy of the hook script
(`…/cc-usage-stats/hooks/codex-session-hook.sh`) in `~/.codex/hooks.json`
(`$CODEX_HOME/hooks.json` if set) for SessionStart, UserPromptSubmit,
Pre/PostToolUse, PermissionRequest, Pre/PostCompact, Stop and SessionEnd,
with the same rules as for Claude: your hooks are kept, a one-time
`hooks.json.cc-usage-stats.bak` is saved first, and turning the toggle off
removes ours.

**Codex runs a hook only once you trust it.** After turning this on,
Settings shows **Codex trust: Not trusted yet (k of 9)** and a **Trust in
Codex** button: one click records Codex's trust for these nine hooks only
— the same records approving them in Codex's `/hooks` writes to
`config.toml` (a backup is saved first; nothing else in it changes).
Codex sessions started afterwards show up. You can also trust them in
`/hooks` yourself; either way the status turns to **Trusted**, read from
Codex's own trust records. The button refuses (and says so) when
`config.toml` writes hook trust in a form it can't edit exactly — inline
tables, escaped keys, CRLF line endings; use `/hooks` then. Turning the
toggle off removes our trust records along with the hooks. Trust covers the hook command, not the script, so app
updates don't need re-trusting. Codex keys trust by a hook's position in
`hooks.json`: ours always go *after* your groups, and the app refuses (and
tells you why) to rewrite a file where fixing ours would move one of
yours. The same goes for turning the toggle off: if you added groups after
ours, removing ours would shift them and Codex would ask you to trust them
again, so the app leaves the file alone and says so — remove our entries by
hand, or move them to the end of each event and switch it off again.

Codex 0.149 fires no hook when you interrupt a turn (Esc), so an
interrupted session shows Working until its next event.

#### Gemini sessions

Optional, off by default: **Settings → General → Show active Gemini
sessions**. Sessions of Google's **Antigravity CLI** (`agy`, interactive or
`agy -p`) then join the same list with a **Gemini** badge after the title
(the tooltip starts with "Gemini ·"), whichever model the session runs.
Rows show the folder. They show:

- **Working** from the prompt to the end of the turn;
- **Waiting for input** when the reply ends on a question for you;
- **In background** when agy reports work still running after the reply
  (it doesn't say how much, so there's no count);
- **Error** when the turn failed — **Usage limit reached** for a quota
  error (`RESOURCE_EXHAUSTED`), **Can't reach Gemini** for a network one —
  with agy's message on hover.

agy has no hook for a permission prompt, so a session waiting for your
approval shows Working; an interrupted turn (Esc) shows as Done. Clicking
works as for Claude: an `agy` run inside a Claude desktop session opens
that session; otherwise its terminal app comes forward.

The app adds one named hook, `cc-usage-stats`, to agy's global
`~/.gemini/config/hooks.json` for SessionStart, Pre/PostInvocation,
Pre/PostToolUse and Stop, pointing at its own copy of the script
(`…/cc-usage-stats/hooks/gemini-session-hook.sh`). Your other named hooks
are left as they are, a one-time `hooks.json.cc-usage-stats.bak` is saved
first, and turning the toggle off removes ours. agy runs hooks without a
trust step, so sessions started afterwards show up. agy's `Stop` event
carries no reply text: at the end of a turn the script reads the last line
of that conversation's transcript (the reply that ended it) to spot a
closing question. Switching our hook off in agy's `/hooks` doesn't stick —
the app repairs it at its next launch; use the toggle instead.

### Codex usage

Optional, off by default: **Settings → Accounts → Track Codex usage**.

- **Passive (default).** The Codex CLI writes every session to
  `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl` (under `$CODEX_HOME`
  instead of `~/.codex` when that is set, here and for `config.toml`
  below), and each turn logs the
  account's rate limits. The app watches that folder (FSEvents) and shows
  the newest reading. Local and read-only — no credentials, no network.
  Only the main `codex` limit is shown; per-model Codex limits are not.
- **Readings go stale between sessions.** A log line is only true as of
  when Codex wrote it, hence "as of N ago". Once a window's reset time
  has passed it shows **0%** instead of the old number. Before that, the
  number can still be out of date (OpenAI may reset early).
- **Live polling (opt-in).** Every 5 minutes and on wake the app starts
  the Codex CLI's own `codex app-server` for about a second and asks it
  for the account's rate limits (`account/rateLimits/read`; nothing else
  is sent). Because it is Codex itself, Codex renews its ChatGPT sign-in
  when needed and writes the new tokens to `~/.codex/auth.json`, as any
  `codex` run does — so live readings no longer stop when the access
  token expires (about every 10 days). The CLI is looked for in
  `~/.local/bin`, `/opt/homebrew/bin`, `/usr/local/bin`, then your login
  shell's `PATH`, then the Codex desktop app's bundled CLI. If Codex says
  it isn't signed in, that is shown ("Codex: codex account authentication
  required…" — run `codex login`).
- **Fallback.** Only when the app-server can't answer at all (no CLI
  found, it won't start, times out, or is too old), the app calls
  `https://chatgpt.com/backend-api/wham/usage` with the sign-in from
  `~/.codex/auth.json` instead. That path only reads the file and
  **never refreshes** the token (Codex refresh tokens are single-use;
  refreshing out-of-band would sign the CLI out), so with an expired token
  it reports **"Codex sign-in expired — run `codex` once to refresh it."**
  Either way the session logs keep the display going, and whichever source
  has the newer reading wins. Design notes:
  [app-server spec](docs/superpowers/specs/2026-10-08-codex-app-server-design.md),
  [original spec](docs/superpowers/specs/2026-10-07-settings-window-and-codex-usage-design.md).

### Gemini usage

Optional, off by default: **Settings → Accounts → Track Gemini usage**.
For Gemini used as an agent through Google's **Antigravity CLI** (`agy`).

- **How it reads.** Every 5 minutes, on wake and when you click **Read
  now**, the app runs `agy -p /usage --output-format json` and shows each
  limit it reports. Models in a group share a 5-hour and a weekly limit:
  **Gemini Models** (Gemini Flash and Pro) and **Claude and GPT models**
  (Claude and GPT-OSS run through Antigravity); paid plans add a separate
  weekly **Gemini 4 Argon** limit. Which limits appear depends on your
  plan — the app shows whatever `agy` lists, labelled by group and
  window, and reads window names like `weekly`, `5h` or `2d`. `agy` answers `/usage` without starting an agent turn, so a read
  spends none of your quota; it takes about 3 seconds. `agy` reports what
  is *left*; the app shows it as used, like the other windows.
- **Signed in as `agy` is.** The app keeps no Google credentials: `agy`
  uses its own sign-in. The CLI is looked for in `/opt/homebrew/bin`,
  `/usr/local/bin`, `~/.local/bin`, then your login shell's `PATH`. If it
  can't be found or answers with an error (not signed in, say), that
  message is shown in Settings and the dropdown, and the last good
  reading stays up with its age. A read never opens `agy`'s login page in
  your browser; to sign in again, run `agy login` in a terminal.
- **AI credits** (`agy`'s `/credits`) are not shown.

### Usage MCP server

Optional, off by default: **Settings → General → Usage MCP server for
Claude Code** (and **Also register with Codex**). Agents then get one
read-only tool, `get_usage`, with the same readings the dropdown shows, so
they can plan around them — route reviews to Codex when Claude's weekly
window is tight, pick a cheaper subagent model, or wait for a reset before
a large fan-out.

- **What it returns.** One JSON object: for Claude (5-hour when the
  account has one, weekly, each
  per-model weekly window), Codex (each window of the newest reading —
  session log, app-server or endpoint, named in `source`) and Gemini
  (each limit from the app's last `agy /usage` read, with its `group`,
  `window` and, when known, `window_minutes`; `available: false` while
  Gemini tracking is off):
  `used_percent`, `resets_at`, `seconds_to_reset`, weekly `pace`
  (on-pace percent, ahead or not, projected time at 100% — which is not
  the reset), the 5-hour `forecast_seconds_to_cap`, plus `as_of`,
  `age_seconds` and `stale` (older than 15 minutes) per source. A Claude
  window the latest poll did not report (it was carried over from an
  earlier one) carries its own `captured_at`, `age_seconds` and `stale`,
  which override the source's for that window. Every time
  comes as epoch seconds, UTC `*_iso` and `*_local` — your wall time with
  the weekday spelled out (`Monday 2026-10-19 11:00 BST`), so agents quote
  the day instead of working it out. A window whose reset has passed
  reports 0% with `reset_passed: true`. While usage credits are on, the
  Claude section also carries `usage_credits`: `limit`, `used` and
  `remaining` in currency units (`limit`, `remaining` and `used_percent`
  are null when unlimited), `currency`, and the reset on the 1st of next
  month (`resets_at`, `*_iso`, `*_local`). Facts only — no advice.
- **How it runs.** The agent launches
  `~/Library/Application Support/cc-usage-stats/bin/ccusagestats --mcp-server`
  — a symlink every launch of the app repoints at the running copy's
  `Contents/MacOS/CCUsageStats` — a stdio MCP server that reads `state.json`, `history.jsonl`,
  `gemini.json` and `~/.codex/sessions`, and exits when the agent does. No port, no network,
  no Keychain; it works whether or not the menu-bar app is running (stale
  data is marked as such).
- **Registration.** Claude Code: `claude mcp add-json --scope user
  cc-usage-stats …` (user scope, every project); the CLI writes its own
  `~/.claude.json`. Codex: a `[mcp_servers.cc-usage-stats]` table appended
  to `~/.codex/config.toml` — nothing else in the file changes, a one-time
  backup `config.toml.cc-usage-stats.bak` is written first, and turning the
  toggle off removes exactly that table. Both name the link, not the
  bundle, so moving or reinstalling the app needs nothing: the next launch
  repoints the link. Registrations from v0.14 and earlier (which named
  the bundle path) are moved to the link at launch — only if you had
  registered, with the same CLI / backup rules. A copy Gatekeeper runs
  from a temporary *App Translocation* path (opened straight from
  Downloads) doesn't touch the link and registers its own path; move it to
  Applications. A hand-made entry (another command, extra args or env)
  is never migrated; one with another command shows **Registered for
  another copy** with **Repair**. If `bin/ccusagestats` is something
  other than a symlink, it's left alone and the bundle path is used.
- **By hand / one-off:**

  ```bash
  claude mcp add-json --scope user cc-usage-stats '{"type":"stdio","command":"'"$HOME"'/Library/Application Support/cc-usage-stats/bin/ccusagestats","args":["--mcp-server"]}'
  ```

- **Telling agents when to use it** is up to you. **Agent instructions →
  Copy** puts a ready-made section on the clipboard for your
  `~/.claude/CLAUDE.md` or `AGENTS.md`: what `get_usage` returns, how to
  connect it (the `claude mcp add-json` command and the Codex
  `config.toml` table, with the link's path), and starter rules — e.g.
  route reviews and mechanical work to Codex when Claude weekly is ahead
  of pace or above 70%. Edit the rules to taste.
  Design notes: [spec](docs/superpowers/specs/2026-10-08-usage-mcp-server-design.md).

### Update check

Shortly after launch (30 s) and then once a day, the app asks GitHub
for the newest release
(`GET https://api.github.com/repos/dmytro-vovk/cc-usage-stats/releases/latest`,
unauthenticated, no cookies or identifiers) and compares its tag with
the running version (semver; drafts and pre-releases are ignored). When
the release is newer, the dropdown shows **Update available: vX.Y.Z**,
which opens the download page at
[ccusagestats.app](https://ccusagestats.app/); Settings → General adds
a **Download from ccusagestats.app** link to the same page.
Each new release is also announced once with a macOS notification
("Update available: vX.Y.Z"); clicking it opens the same download
page. Permission to notify is asked the first time
there is a release to announce, not at launch; refusing it (or turning
the app off in System Settings → Notifications) leaves the dropdown and
Settings links as the only signal. Once the notification has actually
been posted its tag is remembered, so daily checks and relaunches don't
repeat it; one that never went out (the permission prompt left
unanswered, or refused) is tried again on later checks, which is silent
while permission stays off. A minute after the screen is unlocked the
app checks again if the last check is an hour old, and while a newer
release is still waiting, the first unlock of each day posts the
notification again, so it shows up when you sit down rather than
overnight while the screen was locked (locking again inside that minute
cancels it). A temporary banner is gone in a few seconds, seen or not:
to keep it on screen until dismissed, choose **Persistent** in System
Settings → Notifications → CCUsageStats. (The app asks macOS for that
style by default, but a Mac where it is already registered keeps its
setting.) A Focus still mutes it; it is then only in Notification
Centre.
Nothing is downloaded or
installed automatically — install the new version yourself.

- **Off switch:** Settings → General → **Check for updates**. Off means
  no request at all, no notification, and hides the row.
- **Backoff:** a failed check retries after 30 minutes, doubling up to a
  day. GitHub allows 60 unauthenticated requests an hour per IP; when it
  answers with a rate limit, the app waits for GitHub's `Retry-After` /
  `x-ratelimit-reset` hint (at least 15 minutes, at most a day), and
  **Check now** stays disabled until then.
- **Wake from sleep** checks again only if a check fell due while asleep.
- Builds without a real version (run from Xcode, reporting 0.0.0) and
  `--mcp-server` processes never check.
- Firewalls such as Little Snitch will ask about the new destination
  `api.github.com`; denying it just leaves the row hidden.
- `CCUS_RELEASES_URL` overrides the endpoint for testing (e.g.
  `file:///tmp/latest.json` with a fake newer `tag_name`).

### URL commands

`ccusagestats://` URLs drive the app from launchers (Raycast, Alfred,
Shortcuts' *Open URLs*) or scripts:

| URL | Does |
|---|---|
| `ccusagestats://refresh` | Polls now: Claude usage, Codex, Gemini, the status page |
| `ccusagestats://settings?tab=general` | Opens Settings on **General** (also `accounts`, `alerts`; no `tab` = General) |

```bash
open "ccusagestats://settings?tab=alerts"
```

The app is launched first if it isn't running. There is no "open the
dropdown" command: a menu-bar extra panel only opens on a real click.
Anything else is ignored
and logged (`/usr/bin/log show --predicate 'subsystem == "dev.dv.ccusagestats" && category == "url"'`).

### Set / Change OAuth Token

The sheet opens via **Set token… / Change token…** on the Accounts tab
of the [Settings window](#settings-window) (or **Set a token…** in the
dropdown's no-token row). The existing Keychain entry is left untouched until a new
token is successfully verified — cancelling leaves everything as it
was. A 401/403 from Anthropic surfaces inline; the existing-good token
is not overwritten by a bad new one.

### Connect Claude account

Optional. Click **Connect Claude account** — in the dropdown's connect
prompt, or **Connect account** on the Accounts tab of the Settings
window — to unlock the per-model weekly windows (e.g. "Fable
weekly") in the dropdown and pill.

This runs a standard PKCE OAuth authorization-code flow in your
default browser: the app opens `claude.com`'s authorize page requesting
only the `user:profile` scope, listens on a loopback-only ephemeral
port for the redirect, and exchanges the returned code for a token once
the browser lands on the local "You can close this window and return
to CCUsageStats." confirmation page. Nothing is pasted by hand.

While the browser step is open the button reads **Connecting…** with a
**Cancel** button beside it. Declining on Claude's consent page ends the
attempt immediately with a message. If the browser shows some other
error instead of the confirmation page, click **Cancel** and try again;
otherwise the attempt gives up on its own after 5 minutes.

The resulting session is stored in its own Keychain item (service
`cc-usage-stats`, account `oauth-session`) — separate from the legacy
pasted token (account `oauth-token`), which is left untouched.

If you never connect, the app works on the response-header path exactly
as before; only the per-model row and pill segment are unavailable. If a
connection **lapses** — the grant is revoked, expires beyond refresh, or
turns out not to carry `user:profile` — the app notices on the next poll,
without needing a restart. Revocation is the common case, and it does not
wait for the access token to expire: the very next request is rejected and
that rejection is what the app acts on. What happens next depends on
whether a pasted token is also set:

- **With a pasted token**, the app falls back to the response-header
  path on the same poll, and the dropdown asks you to reconnect. The
  per-model rows and the model pill segment **disappear** rather than
  freezing at their last value: the header path cannot see per-model
  windows, so it is not allowed to keep one on screen under a "Last
  updated 4s ago" it has no way to make true.
- **Without one**, there is nothing left to poll with. The app stops
  polling, says **Claude account connection expired.** with a
  **Reconnect Claude account** button, and deletes the dead
  `oauth-session` Keychain item so the next launch doesn't rebuild
  itself around a grant the server has already refused.

A network outage or a server error is *not* a lapse and never triggers
any of that — those stay on the ordinary transient/offline path.

To disconnect deliberately, delete the `oauth-session` Keychain item
(see [Uninstall](#uninstall) for the exact command) **and restart the
app** — a running poller holds the session in memory and does not re-read
that item, so the delete only takes effect at the next launch. After the
restart the pasted token keeps the 5h/7d path working. To end the grant
server-side as well, revoke the app in your Claude account settings; that
one the app picks up on its next poll.

### Token lifetime

The two ways of supplying a token do **not** last equally long:

| Source | Lifetime |
| --- | --- |
| `claude setup-token` output, pasted by hand | long-lived |
| **Paste from Claude Code Keychain** | short-lived (~8h observed) |

`claude setup-token` prints a long-lived token to your terminal, but what
it writes into Claude Code's own Keychain item is the ordinary short-lived
access token the CLI uses. Importing from the Keychain therefore gives you
a menubar that works for hours, not months.

The app makes this visible rather than letting it fail silently:

- Right after a Keychain import, the Settings dialog says when that token
  expires and points at `claude setup-token` as the durable alternative.
- Within the final hour, the dropdown shows a **Token expires in …**
  caption.
- Once Anthropic rejects it, the dropdown offers **Re-import from Claude
  Code Keychain** — one click to pick up whatever token the CLI has since
  rotated in. If the Keychain still holds the same rejected token, the app
  says so instead of retrying into another 401.
- When a re-import finds nothing, the app names the reason rather than
  reporting a flat miss: the CLI's token expired (and how long ago),
  macOS denied access to the item, the entries carry no claude.ai OAuth
  token, or Claude Code has no credentials at all. Each one needs a
  different next step, so each one reads differently.
- With no token stored at all, the dropdown says **No token set.** — the
  API hasn't rejected anything, so it doesn't claim otherwise.

The pasted / imported token is never refreshed by the app: when it
lapses, you re-import or paste a new one. A **connected account** is
different — its OAuth session carries its own refresh token, and the app
does renew it automatically, in the background, shortly before the
access token expires, writing the rotated session back to the
`oauth-session` Keychain item. Refreshes are serialized so two polls
can't rotate the same grant twice; a refresh that fails on a network
error, a 5xx, a timeout (408) or a rate limit (429) is retried on the next
poll, while an outright rejection retires the connection as described in
[Connect Claude account](#connect-claude-account). A usage request the
server answers with a 401 gets one more chance: the app refreshes the
token once and asks again, since the server can retire an access token
before its stated expiry. A revoked grant fails that refresh too (or the
fresh token is refused as well), and that retires the connection the same
way — without waiting for the access token's own expiry.

The app never reads Claude Code's Keychain on a timer: every probe
happens under an explicit click, so the macOS access prompt only ever
appears while you're at the keyboard. Claude Code's `refreshToken` is
deliberately left unread — exchanging it could rotate the CLI's own
credential out from under it.

## How it works

The app gets its rate-limit numbers from one of two data sources,
depending on whether you've connected an account:

- **Response headers (default, no connection needed).** The app polls
  Anthropic's `POST /v1/messages` endpoint with a long-lived OAuth
  token — a billed 1-token request. Anthropic includes rate-limit
  headers (`anthropic-ratelimit-unified-{5h,7d}-{utilization,reset}`)
  on every successful response. This is the only source available to a
  pasted `claude setup-token` token, and it carries the 5-hour and
  7-day windows only — the headers have no way to express a per-model
  limit.
- **`GET /api/oauth/usage` (after [Connect Claude
  account](#connect-claude-account)).** A plain GET, so it costs no
  quota. It returns `five_hour` and `seven_day` as top-level
  `{utilization, resets_at}` objects. `"five_hour": null` means the
  account has no 5-hour limit (verified Ultra) and clears the cached 5h
  window; an object without `utilization` (between two windows) keeps it.
  On the header path, 7-day headers with no 5-hour headers mean the same. Per-model weekly caps arrive in
  a `limits` array: each entry with `kind: "weekly_scoped"` and a
  `scope.model.display_name` (e.g. `"Fable"`) becomes a model row,
  keyed `seven_day_<name>`; surface-scoped entries (e.g. Cowork) are
  not models and are ignored. Older responses instead carried one
  top-level `seven_day_<model>` key per model — still parsed, and they
  now arrive as `null`. Not every `seven_day_*` key is a model window,
  though — `seven_day_oauth_apps` shares the prefix but is deliberately
  filtered out and never rendered as a row. Each poll logs the
  response's key set (names and percentages only) to the system log
  under subsystem `dev.dv.ccusagestats`, category `usage`. This requires the `user:profile` OAuth scope, which a
  pasted token does not carry, so it's only used once a scoped session
  exists. The dropdown row's label is derived from the model name the
  API reports (e.g. "Fable weekly"), so a renamed or newly added model
  appears with no code change.

When a scoped session is available the app prefers it (every window,
no quota cost) and falls back to the pasted token's header path only on
a refusal — an insufficient-scope response, a rejected session token, or
a 200 with no recognizable window. Transient network failures and 429s
do **not** trigger the fallback; they're retried on the scoped path
itself and accumulate toward the offline state like any other poll.
Either way, the app parses the response, writes it to a cache file, and
renders the menubar and dropdown from that cache.

Polling cadence is adaptive:

| Utilization | Next-poll delay |
| --- | --- |
| 0–98% | 60s |
| >98% & <100% | 10s (tight tracking near the cap) |
| 100% | sleep until 30s before the window resets (≥10s minimum); a failed poll goes back to 60s |
| 429 | exponential backoff 60→120→240→…→cap 600s |
| Wake from sleep | immediate refresh (no delay) |

Roughly 9 input tokens per poll on Haiku → **sub-cent per day** of API
spend at the 60s cadence.

The OAuth token is stored in macOS Keychain (service `cc-usage-stats`,
account `oauth-token`). It is never logged or written outside Keychain.

Sample history is appended to
`~/Library/Application Support/cc-usage-stats/history.jsonl` and trimmed
to the current 5-hour window — or, for an account with no 5-hour limit,
to the current weekly window, at one sample every five minutes. It
survives app restarts so the chart
isn't blank after relaunch. Polls taken after a window has reset — while
the API has not yet started the next one — are not recorded: they would
carry the expired window's percentage into the next window's chart.

See [docs/superpowers/specs/2026-04-25-cc-usage-stats-poller-design.md](docs/superpowers/specs/2026-04-25-cc-usage-stats-poller-design.md)
for the original v0.2 design and
[docs/superpowers/specs/2026-07-27-fable-usage-meter-design.md](docs/superpowers/specs/2026-07-27-fable-usage-meter-design.md)
for the per-model weekly meter and connect flow (some details have
evolved in both — this README is the current source of truth).

## Install

Requires macOS 13+ and Xcode 26 or newer (CI uses 26.6). Older Xcode
still compiles the project but ignores its Swift 6.2 concurrency settings
(`MainActor` default isolation), so the build runs with different
threading. Apple Silicon — `scripts/build.sh` produces an arm64-only binary.

```bash
./scripts/install-dev.sh
```

Builds a Release `.app` into `dist/`, copies it to `~/Applications/`,
and launches it. Or download the signed, notarized `.dmg` of the latest
release from [ccusagestats.app](https://ccusagestats.app/) (every
release, with a `.zip` as well, is on the
[Releases page](https://github.com/dmytro-vovk/cc-usage-stats/releases))
and drop the `.app` into `/Applications/`.

On first launch the menubar shows a red ⚠︎ triangle (no token yet).
Click it → **Set a token…** (opens Settings → Accounts → **Set
token…**). Two ways to provide a token:

- **Paste manually — recommended.** In a terminal: `claude setup-token`.
  Copy the resulting `sk-ant-oat01-…` value, paste into the SecureField,
  click **Save & Test**. This token is long-lived.
- **Read from Claude Code Keychain.** Click the **Paste from Claude
  Code Keychain** button. macOS shows a one-time access prompt; allow
  it. The field auto-populates; click **Save & Test**. Convenient, but
  this token expires in hours — see [Token lifetime](#token-lifetime).

The token is then stored in our own Keychain entry; subsequent launches
don't prompt.

If you had this app's Phase 1 statusline integration installed, v2+
automatically restores your `~/.claude/settings.json` on first launch
and writes a sentinel at `~/Library/Application Support/cc-usage-stats/v2-migrated`
to make the migration idempotent.

## Uninstall

```bash
# Quit + remove the app
killall CCUsageStats 2>/dev/null
rm -rf ~/Applications/CCUsageStats.app

# Forget the OAuth token in Keychain
security delete-generic-password -s cc-usage-stats -a oauth-token

# Forget the connected-account session, if you connected one
security delete-generic-password -s cc-usage-stats -a oauth-session

# Remove the session hooks first: turn off Settings → General → Show
# active Claude Code sessions (or delete the entries whose command ends in
# session-hook.sh from ~/.claude/settings.json)

# Same for Codex, if you turned it on: turn off Settings → General → Show
# active Codex sessions, which removes the hooks and Codex's trust records
# for them (or delete the entries whose command ends in
# codex-session-hook.sh from ~/.codex/hooks.json, and their
# [hooks.state."…"] tables from ~/.codex/config.toml)

# Same for Gemini, if you turned it on: turn off Settings → General → Show
# active Gemini sessions (or delete the "cc-usage-stats" entry from
# ~/.gemini/config/hooks.json)

# Unregister the usage MCP server first: turn off Settings → General →
# Usage MCP server (or: claude mcp remove --scope user cc-usage-stats, and
# delete the [mcp_servers.cc-usage-stats] table from ~/.codex/config.toml)

# Remove cache + history + sentinel + session records + hook script + the
# bin/ccusagestats helper link
rm -rf ~/Library/Application\ Support/cc-usage-stats/

# (Optional) remove the dev code-signing identity created by setup-signing.sh
security delete-identity -c "CCUsageStats Dev"
```

## Privacy

- One outbound HTTPS connection per minute to `api.anthropic.com` at
  the baseline cadence; up to once every 10 seconds when within 2% of
  the cap.
- One request every 5 minutes to `status.claude.com` (Anthropic's public
  status page) for the incident banner, and one a day to `api.github.com`
  for the [update check](#update-check). Both are unauthenticated and
  carry no identifiers.
- No telemetry, no analytics, no other servers.
- OAuth token and connected-account session in Keychain only. Never
  logged.
- Connecting an account opens your default browser to `claude.com` for
  authorization; the redirect is captured by a loopback-only listener
  on your own machine (see [Connect Claude
  account](#connect-claude-account)) — no third party sees the
  callback.
- Session tracking adds hooks to `~/.claude/settings.json`; they write each
  session's state (session id, folder, event name, notification text; at
  the end of a turn the last few hundred characters of Claude's reply, the
  running background tasks' descriptions and commands, and any error
  message) to `~/Library/Application Support/cc-usage-stats/sessions/` and
  nowhere else. No prompts, tool input or output are stored.
- Gemini session tracking (off by default) adds a hook to
  `~/.gemini/config/hooks.json` that writes the same kind of record: the
  conversation id, folder, event name, and at the end of a turn the last
  few hundred characters of the reply (read from that conversation's
  transcript) or agy's error message.
- Codex tracking (off by default) reads `~/.codex/sessions` locally.
  Opt-in live polling runs the Codex CLI (`codex app-server`) every 5
  minutes; Codex itself contacts OpenAI and may renew its sign-in in
  `~/.codex/auth.json` (and writes its usual state under `~/.codex`), as
  any `codex` run does. The app itself writes nothing there. Only if the
  CLI can't answer does the app send one request to `chatgpt.com` with
  the CLI's existing sign-in, read-only.
- Gemini tracking (off by default) runs the Antigravity CLI
  (`agy -p /usage`) every 5 minutes; `agy` contacts Google with its own
  sign-in. The app sends nothing else and stores only the quota reading.
- The usage MCP server (off by default) only reads local files and
  answers the agent that launched it over stdio; it opens no port and
  makes no requests. What an agent does with the numbers is up to the
  agent (they can end up in its transcript).
- On disk under `~/Library/Application Support/cc-usage-stats/`:
  - `state.json` — latest rate-limit numbers + capture timestamp.
  - `history.jsonl` — sample log for the sparkline (current 5h window only; for an account with no 5-hour limit, the current weekly window, one sample per five minutes).
  - `gemini.json` — the last Gemini quota reading, for the MCP server
    (removed when Gemini tracking is switched off).
  - `v2-migrated` — empty sentinel.

## Scripts

```bash
./scripts/setup-signing.sh   # one-time: stable self-signed code-signing identity
./scripts/build.sh           # builds dist/CCUsageStats.app
./scripts/install-dev.sh     # build + copy to ~/Applications + relaunch
./scripts/release.sh v0.X.Y  # builds dist/v0.X.Y/{zip,dmg} for a release
./scripts/render-menubar-shots.sh   # regenerates docs/screenshots/menubar-*.png from the pill renderer
./scripts/compose-what-you-see.py   # composes the README's icon + pill-states image from them (python3 with Pillow, rsvg-convert)
./scripts/capture-window.sh <name>  # captures the open dropdown/Settings window to docs/screenshots (python3 with pyobjc Quartz)
```

**Signing.** `build.sh` signs with the first identity it finds:
`$SIGN_IDENTITY` (`-` forces ad-hoc), then a **Developer ID
Application** certificate, then the self-signed `CCUsageStats Dev` from
`setup-signing.sh` (optional), then ad-hoc. Developer ID builds also get
the hardened runtime and a secure timestamp. `release.sh` uses Developer
ID when the keychain has it and falls back to ad-hoc, saying so.

**Notarization.** With Developer ID, `release.sh` notarizes and staples
the app and the dmg, provided a `notarytool` keychain profile exists
(default name `cc-usage-stats`, override with `NOTARY_PROFILE`). Create
it once:

```bash
xcrun notarytool store-credentials cc-usage-stats --apple-id <you@example.com> --team-id <TEAMID>
```

Without the profile the artifacts are signed but not notarized, and a
downloaded copy still gets Gatekeeper's warning.

**Why Developer ID.** The OAuth-token Keychain entry's ACL has two
checks. Its *trusted application* entry is pinned to the designated
requirement. Its `partition_id` is derived from the signer's Team ID, or
from `cdhash:<hash>` when there is none: that's always the case for
ad-hoc and self-signed builds (`TeamIdentifier=not set`). With no Team
ID, every build that changes a build input (even a plain `git commit`,
since the build number is the commit count) lands outside the partition.
macOS then asks for Keychain access on first launch: **Always Allow**
adds that build, and denying leaves the menubar on "Token rejected".
Little Snitch likewise pins ad-hoc apps to a checksum and flags each
build as "modified". A Developer ID signature carries a Team ID, and
its designated requirement names that team rather than a hash, so updates should keep Keychain access and firewall rules.
Expect one last round of prompts on the first Developer ID build, since
the identity itself changes. (Keychain behaviour measured on macOS
26.5.2 and re-checked on macOS 27 on 2026-10-08.)

Recovery is one click: the dropdown's **Re-import from Claude Code
Keychain** button (v0.6.9+) re-reads whatever token the CLI currently
holds, with nothing to retype. That token is short-lived, though — for an
entry you'd rather re-authorise rarely, paste `claude setup-token` output
instead. See [Token lifetime](#token-lifetime).

## Manual test checklist

See [docs/manual-test-checklist.md](docs/manual-test-checklist.md).

## Contributing

PRs welcome. Run `xcodebuild test -scheme CCUsageStats -destination 'platform=macOS' -project CCUsageStats/CCUsageStats.xcodeproj -only-testing:CCUsageStatsTests` before submitting; the unit suite covers all the pure pieces (parser, store, poller state machine, forecast, history).

The suite is safe to run against a machine that uses the app. The unit
bundle is hosted in the app, so `xcodebuild test` launches real app
instances; `TestEnvironment.isRunningTests` redirects the Keychain item to
`cc-usage-stats.tests.<pid>` and all app state to a per-process scratch
directory under `$TMPDIR`, and skips the settings migration. Tests hand
each view model a throwaway `UserDefaults` suite instead of `.standard`.
Your stored token, menu-bar preferences, `history.jsonl` and
`~/.claude/settings.json` are never touched.

Screenshots under `docs/screenshots/` come from two places. The menu-bar
pills (`menubar-*.png`, six states), the icon + pill-states composite
(`what-you-see-*.png`) and the header icon (`app-icon.png`) are generated:
`scripts/render-menubar-shots.sh` runs `MenuBarScreenshotRenderTests` with
`CCUS_RENDER_SHOTS` set and writes the pills from the app's own renderer,
light + dark at 4×, and `scripts/compose-what-you-see.py` (Pillow +
`rsvg-convert`) lays them out beside the icon from `icon-master.svg`. Edit
the states in the test; no outage or Codex quota has to be live. The
dropdown and Settings shots are window captures of the real app at 2×
(`scripts/capture-window.sh <name>`, which finds the window id and runs
`screencapture -o -l` on it), light and dark. To capture the other
appearance without changing the system setting, launch with
`open -a CCUsageStats --args -CCUSAppearance light` (or `dark`); without
the flag the app follows the system. Open what you're capturing with a
[URL command](#url-commands) — `open "ccusagestats://settings?tab=accounts"`
— rather than synthetic clicks (the dropdown still needs a real click on
the menu-bar item). Bump the `?v=` stamp on README image
URLs whenever a shot changes.

This is a personal-use app shipped to scratch one specific itch (a menubar reminder of Claude.ai usage). Don't expect a roadmap. Bug reports + small targeted PRs are the most likely things to land.

## License

MIT — see [LICENSE](LICENSE).

This project is not affiliated with or endorsed by Anthropic. "Claude" and "Claude.ai" are trademarks of Anthropic.
