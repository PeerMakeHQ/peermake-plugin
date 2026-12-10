# PeerMake plugin for coding agents

A skill and MCP connection that lets your coding agent hand a web app to [PeerMake](https://peermake.app).
PeerMake builds, checks and hosts web apps. Each app gets its own private SQL database and optional
Google sign-in, and every change is built, type-checked, tested and opened in a real browser before it
is saved or published.

Use it when the app your agent built (or is building) needs sign-in, a database or a public address.
Your agent describes the app to PeerMake's own agent over MCP, follows the work and shows you the
preview. You approve publishing, secrets, custom domains and reading live data on PeerMake yourself.

- MCP server: `https://peermake.app/mcp` (remote, streamable HTTP, OAuth sign-in)
- Guide: https://peermake.app/docs/use-your-own-agent
- Privacy: https://peermake.app/privacy · Terms: https://peermake.app/terms · Contact: support@peermake.app

You need a PeerMake account. The Free plan needs no card and includes a one-time credit allowance, one
app and a private preview; publishing and custom domains start on the Starter plan. Full source
(`.zip`) and database (`.sql`) export are available on every plan.

## Install

**Claude Code**

```sh
/plugin marketplace add PeerMakeHQ/peermake-plugin
/plugin install peermake@peermake
```

Or only the connection: `claude mcp add --transport http --scope user peermake https://peermake.app/mcp`,
then `/mcp` and sign in.

**Skills (any agent that reads `SKILL.md` skills)**

```sh
npx skills add PeerMakeHQ/peermake-plugin
```

**Gemini CLI**

```sh
gemini extensions install https://github.com/PeerMakeHQ/peermake-plugin
```

**Codex**

```sh
codex mcp add peermake --url https://peermake.app/mcp
codex mcp login peermake
```

**Cursor**: [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=peermake&config=eyJ1cmwiOiJodHRwczovL3BlZXJtYWtlLmFwcC9tY3AifQ%3D%3D),
or put `{"mcpServers":{"peermake":{"url":"https://peermake.app/mcp"}}}` in `~/.cursor/mcp.json`.

**VS Code**: `code --add-mcp '{"name":"peermake","type":"http","url":"https://peermake.app/mcp"}'`

**Claude (web and desktop) and ChatGPT**: add `https://peermake.app/mcp` as a custom connector; the
steps are in the [guide](https://peermake.app/docs/use-your-own-agent).

## What is in this repository

- `skills/peermake/SKILL.md`: the skill (also copied into `plugin/`).
- `plugin/`: the Claude Code plugin (`.claude-plugin/plugin.json`, `.mcp.json`) and the same plugin in the Agent Plugins format (`plugin.json`, `mcp.json`).
- `.claude-plugin/marketplace.json`: a Claude Code marketplace with that one plugin.
- `gemini-extension.json` and `GEMINI.md`: the Gemini CLI extension.
- `server.json`: the entry in the official MCP Registry (`io.github.PeerMakeHQ/peermake`).

This repository holds public listing files only. It contains no PeerMake source code.
