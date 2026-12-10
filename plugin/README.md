# PeerMake

PeerMake builds and hosts web apps with their own database and sign-in. Connect it to your agent to list your apps, start new ones and hand your requests to PeerMake’s own agent, which builds and checks every change; your agent follows the work, answers its questions with you and shows you the preview. Publishing, secrets, custom domains and your users’ data are always approved by you on PeerMake. Your agent works only in the one workspace you pick when you connect it, and you can revoke it in Settings at any time. Works with a free PeerMake account (cardless, 25 one-time credits, 1 app, private preview). Publishing and custom domains need a paid plan.

Server address: `https://peermake.app/mcp` (remote MCP over streamable HTTP, with sign-in). The full guide: https://peermake.app/docs/use-your-own-agent

## What your agent can do

- List your apps and start a new one.
- Hand a change, or a question about an app, to PeerMake’s own agent, which builds and checks it: it runs as if you had typed it in PeerMake, and your agent passes its questions to you.
- Follow any change in the app, also the ones you make in PeerMake, stop what it sent itself, and show you the preview with screenshots.
- Read the app’s history of changes, its data, its visitors and your credits.
- Ask you to publish, add a secret, connect a domain or read your published app’s data: each is a link to a page on PeerMake where you approve it, signed in as yourself.

A request your agent hands to PeerMake’s own agent uses credits like one you ask for in PeerMake, and needs credits to start. Following requests, previews, history and approvals use none; what PeerMake runs for your app (preview and published hosting, data, file storage, logs and analytics) uses credits as usual.

## Connect

When your agent connects, a PeerMake page opens: sign in, choose the workspace it may work in and press Allow. Disconnect it any time in your workspace’s Settings → Connected agents.

### Claude (web and desktop)

Customize → Connectors → + Add → Add custom connector. Name it PeerMake, paste the server address, press Continue, keep the suggested sign-in settings and press Add. In a chat, turn it on under + → Connectors.

### ChatGPT

On the web, open Plugins, press + and choose Add custom MCP server. Name it PeerMake, paste the server address as the Server URL, choose OAuth, confirm, press Create as a plugin and install it. In a chat, type @ and pick PeerMake.

### Claude Code

```sh
claude mcp add --transport http --scope user peermake https://peermake.app/mcp
```

Then run `/mcp` in Claude Code, choose peermake and sign in.

### Codex

```sh
codex mcp add peermake --url https://peermake.app/mcp
codex mcp login peermake
```

Or in `~/.codex/config.toml`, then `codex mcp login peermake`:

```toml
[mcp_servers.peermake]
url = "https://peermake.app/mcp"
```

### Cursor

[Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=peermake&config=eyJ1cmwiOiJodHRwczovL3BlZXJtYWtlLmFwcC9tY3AifQ%3D%3D), or in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "peermake": {
      "url": "https://peermake.app/mcp"
    }
  }
}
```

### VS Code

```sh
code --add-mcp '{"name":"peermake","type":"http","url":"https://peermake.app/mcp"}'
```

Or run MCP: Add Server from the Command Palette, choose HTTP and paste the server address.

## This package

This folder is a plugin in the Agent Plugins format (`plugin.json`, `mcp.json`) and in Claude’s (`.claude-plugin/plugin.json`, `.mcp.json`), with the same server. Its one skill tells your agent how to hand work to PeerMake:

- `peermake`: Hand a web app to PeerMake when it needs hosting, a private SQL database or sign-in. Use when the person mentions PeerMake or their PeerMake apps, or wants a web app built, previewed or hosted on PeerMake.

Privacy: https://peermake.app/privacy · Terms: https://peermake.app/terms · Contact: support@peermake.app
