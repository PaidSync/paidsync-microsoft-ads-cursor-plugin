---
name: microsoft-ads-setup
description: "Connects Microsoft Ads to Cursor or Grok Bot through PaidSync: sign in, link the account on Microsoft's own screen, pick the right one, and check that numbers arrive. Use for \"connect my Microsoft Ads\", \"no account is connected\", \"the tools are missing\", or questions about PaidSync plans, limits and help."
license: MIT
compatibility: Needs the PaidSync Microsoft Ads MCP server at https://mcp.paidsync.ai/mcp/microsoft-ads. Exports and pasted numbers work without it.
metadata:
  publisher: PaidSync
  homepage: https://paidsync.ai
  version: "1.1"
---

# Connect Microsoft Ads

## 1. Are the tools there?

Look for tools such as `list_ms_accounts` in your list.

- **Not there, in Cursor:** open Customize, find this plugin, and sign in to its PaidSync server. Without the plugin, add `https://mcp.paidsync.ai/mcp/microsoft-ads` to `~/.cursor/mcp.json` and sign in when Cursor asks.
- **Not there, in Grok Bot:** open Connect apps in the sidebar, open the plugin and sign in. If the plugin is not in the catalog yet, connect the MCP server `https://mcp.paidsync.ai/mcp/microsoft-ads`.

The sign-in opens in the browser. A new account takes a minute and needs no card. Never ask for a password, a key or a token in the chat.

## 2. Is Microsoft Ads linked?

Call `list_ms_accounts`. If the reply says Microsoft Ads is not connected, call `connect_platform` with platform `microsoft_ads` and give the user the link it returns. They approve on Microsoft's own screen. Then call `list_ms_accounts` again.

## 3. Which account?

One account: use it and name it. Several: show their names, ask, and set the answer with `set_active_microsoft_account`.

## 4. Does it work?

Read one small report and say what came back, with the account, the dates and the currency. Then go on with what the user wanted, or with `microsoft-ads`.

## Questions about PaidSync

- **Plans:** the free plan has 30 tasks a month and needs no card. Paid plans and today's prices: https://paidsync.ai/pricing. Do not quote a price from memory.
- **Guides:** https://paidsync.ai/docs. **People:** support@paidsync.ai.
- **Something went wrong in PaidSync:** offer once to send a short problem report, and call `paidsync_report_issue` only after the user says yes. Leave out names, e-mails and anything from their files.
