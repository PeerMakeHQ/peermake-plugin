---
name: peermake
description: Hand a web app to PeerMake when it needs hosting, a private SQL database or sign-in, or when the person mentions PeerMake or their PeerMake apps. PeerMake's own agent builds, checks and hosts it; you start the work, follow it and show the preview.
---

# PeerMake

PeerMake builds, checks and hosts web apps. Each app gets its own private SQL database and optional
Google sign-in, and every change is built, tested and opened in a real browser before it is saved.
This plugin connects you to PeerMake's MCP server (`https://peermake.app/mcp`). PeerMake's own agent
makes the changes; you hand it the person's request and follow the work.

Use it when the person wants an app that other people can sign in to, store data in or visit at a
public address, or when they mention PeerMake.

1. Find an existing app with `list_projects` and read it with `get_project`, or start one with
   `create_project`.
2. Describe what the person wants in plain words, with the details from your conversation (who signs
   in, what data is stored, the pages), and send it with `ask_peermake_agent`. Pass `threadId` to
   continue one of the app's threads. Follow it with `get_request`.
3. When PeerMake's agent asks a question, ask the person and pass their answer with
   `answer_question`.
4. When it is done, show the result with `get_preview`. When the person is happy, ask them to
   publish with `request_publish`: they approve it on PeerMake themselves, as they do for secrets,
   custom domains and reading live data.
5. When the PeerMake tools are missing, ask the person to connect PeerMake and sign in when their
   agent asks.

Things to tell the person before you start:

- A request uses credits, like one typed into PeerMake. The Free plan is cardless and includes a
  one-time credit allowance, one app and a private preview; publishing starts on a paid plan.
- They can download the app's full source (`.zip`) and database (`.sql`) from PeerMake at any time.
- Your agent works only in the one workspace they pick when connecting, and they can revoke it in
  Settings → Connected agents.

Do not send PeerMake the person's code, secrets or other private data unless they ask you to; describe
what the app should do instead.
