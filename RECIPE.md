# Agent usage

A compact "Usage" panel at the bottom of the sidebar that shows, for every coding agent you are logged in to or have run in Herdr, how much you used today and this week and how close you are to its rate limits. Each agent is a card you click to open; Claude Code sits first and starts open.

![Agent usage](preview.png)

## What you see

- A block under the Agents list in the sidebar, 330px tall by default (resizable by its top edge), on the `chrome` background with a 1px `border` line on top, 12px side padding, 12px top padding.
- Header row, 18px: "Usage" (12px, medium, `dim`) on the left; on the right how long ago the data was read ("now", "3 min", "2 h", "4 d") or a 12px spinning `spinner.svg` while reading.
- Below it a scrolling list of agent cards, 6px apart:
  - Card: 8px radius, 1px border (`hover` color when closed, `border` when open), background `chrome` when closed, `raised` when open.
  - Card header, 34px, 10px side padding, 8px gaps: the agent's icon (15px; Herdr's own icon from `icons/`), the name (12.5px, medium, `foreground`), a 6px `accent` dot when the agent is running in a pane right now, a pill with one number when the card is closed, and a 13px chevron (right when closed, down when open).
  - The pill (18px tall, 9px radius, `hover` background, 11px text) shows the highest current limit % ("20%", turns `blocked` at 80% and over), or the weekly amount ("$4.10" / "1.2M" tokens), or "N requests" for Cursor, or "–" when the limits can't be read.
  - Open card body, under a 1px `border` line, 10px padding, 9px gaps:
    - Two columns "Today" / "This week" (10.5px `dim` label, 13px medium value) when the agent has token or cost data; "This month" with the request count for Cursor.
    - One block per limit window: a 16px row with the window name ("5 hours", "Week", "Gemini", "Other"…) in `dim`, the reset time (time today, else weekday) in `dim`, and the percent (11.5px medium, right aligned), then a full-width 5px bar (`border` track, fill `accent` < 50%, `ansi3` < 80%, `blocked` above).
    - Or a single `dim` line when there is nothing to show: "Session expired: refreshes when you open the agent", "Not signed in", "Couldn't read limits: offline", "IDE record, 98 d ago", etc.
- Language: Turkish when the system locale is Turkish, English for everyone else (and whenever the locale can't be read). The scanner reports the locale (`Intl` on Windows, `LC_ALL` / `LC_MESSAGES` / `LANG` elsewhere); before the first read the mod tries `Intl` itself. All UI text lives in one `STRINGS` table (`en`, `tr`); the scanner sends window labels as keys (`5h`, `week`, `month`, `gemini`, `other`, `limit`, `<n>m`).

## How it behaves

- Which agents appear: an agent is listed only if it is logged in (its own credential file says so) or has been used in Herdr (running now, present in Herdr's terminal record, or seen running once before — remembered in the mod's `localStorage` "seen"). Agents Herdr reports that this mod doesn't know are listed while running, without data.
- Order: Claude Code always first, then agents running now, then Codex, OpenCode, Antigravity, Kimi Code, Cursor, Copilot.
- Clicking a card header opens or closes it; open cards are remembered (`localStorage` "open", default `["claude"]`). Hovering a header tints it with `hover`; its tooltip lists open panes, plan, and the token breakdown (input / output / cache write / cache read / requests) for today and 7 days.
- Hovering a limit shows "<window>: N% used · resets <day> <hh:mm>".
- A limit whose reset time has passed shows 0% and "new".
- Clicking "Usage" forces a fresh read (also the palette command "Agent usage: refresh"). Otherwise it re-reads every 2 minutes while the window is visible, and re-renders every minute so the "ago" text stays true.
- Agent statuses (working, blocked, done, idle) are not drawn here; only the running dot.
- When the sidebar is narrower than 160px it draws a rail: the first agent's first two limit percentages stacked.

## Built from

- `mods/agent-usage/mod.json`: `"place": "none"`, palette command `agent-usage.refresh`.
- Layout: one block `{ "id": "agent-usage", "type": "block", "content": { "mod": "agent-usage" }, "size": { "px": 330 }, "min": 60 }` added as the last child of the sidebar's `sidebar-lists` column, under the `agents` block.
- `main.js` (a `View`): `agents()`, `theme()`, `exec()`, `appHome()`, `checking()`, `window()`, `layout()` (sidebar width for the rail), `nextCommand()`; `cx.timer.every`, `cx.spawn`, `localStorage`. Icons from Herdr's `icons/<agent>.svg` and `mods/workspace-chrome/{chevron-right,chevron-down,spinner}.svg`.
- `scanner.mjs`, run with `exec("node", ["--use-system-ca", scanner, "--force"?])` (falls back to plain `node` if that flag is unknown). It prints one JSON object `{ at, days, locale, agents: { <key>: { available, loggedIn, unit, today, week, daily, projects, models, limits: { plan, error, stale, snapshot, observedAt, bars: [{ label, percent, resetsAt }] }, month? } }, herdrSeen }`. Incremental cache in `~/.cache/herdr-agent-usage/cache-v1.json`; remote limits cached 4.5 minutes.
- Sources, all read-only:
  - Claude Code: `~/.claude/projects/**/*.jsonl` (assistant `usage`, deduped by message id + request id, priced at API list prices); limits from `GET https://api.anthropic.com/api/oauth/usage` with the token in `~/.claude/.credentials.json`.
  - Codex: `~/.codex/sessions/**/*.jsonl(.zst)` `token_count` events (tokens and the 5h / weekly `rate_limits`).
  - OpenCode: `~/.local/share/opencode/opencode.db`, `message.data` of assistant rows (tokens and OpenCode's own cost).
  - Antigravity: the IDE's `state.vscdb` key `antigravityUnifiedStateSync.userStatus` (base64 protobuf holding base64 protobuf; field 33 → repeated 1 { 1 label, 15 { 1 remaining fraction, 2 { 1 reset seconds } } }, plan at 36.2), grouped into Gemini / other models.
  - Kimi Code: `GET https://api.kimi.com/coding/v1/usages` with `~/.kimi-code/credentials/kimi-code.json`.
  - Cursor: `GET https://api2.cursor.sh/auth/usage` with `cursorAuth/accessToken` from Cursor's `state.vscdb` (monthly request count).
  - Copilot: login detection only.
  - Herdr's own `herdr-core/default/terminals.json` for agents that ran in Herdr.

## Watch out

- The mod reaches the network (Anthropic, Kimi, Cursor endpoints above), runs `node`, and reads files outside its folder: the agents' session logs, credential files and editor state databases. It never refreshes or writes any token.
- Needs Node 22.5+ (`node:sqlite`) for OpenCode, Antigravity and Cursor; older Node just shows those without data. The `ExperimentalWarning` from `node:sqlite` is silenced inside the scanner.
- `--use-system-ca` matters behind TLS-inspecting proxies; without it the limit calls fail with "certificate error".
- Claude cost is an estimate at API list prices, not what a subscription pays.
- Antigravity's quota is only as fresh as the IDE's last run; Kimi's access token lives 15 minutes, so its limits show "Session expired" unless Kimi ran recently.
- The Kimi and Cursor endpoints are unofficial; their responses are parsed defensively and may change.
- App-data paths: Windows `%APPDATA%` / `%LOCALAPPDATA%`, macOS `~/Library/Application Support`, Linux `$XDG_CONFIG_HOME` / `$XDG_DATA_HOME`. Only Windows has been tried.
- A block shorter than about 200px shows Claude open plus two or three closed cards; the list scrolls.
- Herdr remounts the mod on file change; `localStorage` survives, so a broken "open" value is read defensively.

## Done when

- `herdr-app check mods/agent-usage` passes.
- The block appears under Agents; Claude Code is first and open, showing today / this week cost and the 5 hours and Week bars with reset times.
- Only agents that are logged in or have run in Herdr are listed; an agent with no login and no Herdr history (e.g. Copilot never signed in) is absent.
- Clicking a closed card opens it, clicking again closes it, and the state survives a Herdr restart.
- Starting an agent in a pane moves it up and shows the accent dot.
- Clicking "Usage" shows the spinner, then "now".
- Narrowing the sidebar below 160px shows the percent rail.
