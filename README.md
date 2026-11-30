# Agent usage — a Herdr mod

Daily and weekly usage plus rate-limit bars for the coding agents you use — Claude Code, Codex, OpenCode, Antigravity, Kimi Code, Cursor — in a small card list at the bottom of Herdr's sidebar. Shown in Turkish on Turkish systems, English everywhere else.

![Agent usage](preview.png)

## Install

Ask the agent in Herdr to add this mod (paste this repo's URL or its herdr.dev/mods page). It copies `mods/agent-usage/` into `~/.config/herdr-app/mods/` and adds an `agent-usage` block under the Agents list in your layout.

Requires Node.js 22.5+ on `PATH`.

## Privacy

Everything is read locally from the agents' own files. The only network calls are each provider's usage endpoint, made with the token the agent already stored (Anthropic, Kimi, Cursor). Nothing is sent anywhere else and no token is ever refreshed or written.

See [RECIPE.md](RECIPE.md) for the full description.
