# Microsoft Ads by PaidSync.ai, for Cursor and Grok Bot

Ask about your Microsoft Ads in plain words and get the answer from your own account. 11 skills tell the agent how to do the job well: what to read, how to judge it, and what to ask before it changes something.

The plugin connects to your account through PaidSync's hosted Microsoft Ads server, `https://mcp.paidsync.ai/mcp/microsoft-ads`. That server serves Microsoft Ads tools only.

## Install

**Cursor**

1. From the store, once it lists this plugin: open **Customize**, search for **Microsoft Ads by PaidSync.ai** and click **Install**.
2. From this repository: copy it into `~/.cursor/plugins/local/paidsync-microsoft-ads`, then run **Developer: Reload Window**.

```bash
git clone https://github.com/PaidSync/paidsync-microsoft-ads-cursor-plugin ~/.cursor/plugins/local/paidsync-microsoft-ads
```

3. Sign in to PaidSync when Cursor opens the browser, then link your Microsoft Ads on Microsoft's own screen.

**Grok Bot**

1. Open **Connect apps** in the sidebar and search for **Microsoft Ads by PaidSync.ai**, once the store lists it.
2. Until then, ask your Bot to connect the MCP server `https://mcp.paidsync.ai/mcp/microsoft-ads` and sign in. That gives the tools; the skills come with the plugin.

**Only the connection, in any Cursor project:** add this to `.cursor/mcp.json`.

```json
{
  "mcpServers": {
    "paidsync-microsoft-ads": {
      "type": "http",
      "url": "https://mcp.paidsync.ai/mcp/microsoft-ads"
    }
  }
}
```

PaidSync has a free plan with 30 tasks a month and no card. More: [pricing](https://paidsync.ai/pricing).

## Try asking

```text
Audit my Microsoft Ads and rank the problems by money at stake.
Which Bing searches should I block?
Did my Google Ads import come over right?
Is my UET tag recording?
Which keywords should I add on Bing, and what would they cost?
```

## What is in it

| Part | What |
| --- | --- |
| Connection | `paidsync-microsoft-ads`, one hosted server with Microsoft Ads tools only (`mcp.json`) |
| Skills | 11, listed below |
| Commands | 3: `/microsoft-ads-audit`, `/microsoft-ads-report`, `/microsoft-ads-connect` |
| Agent | 1: `paidsync-microsoft-ads-specialist` |
| Rule | 1: `use-paidsync-microsoft-ads` |
| Hooks, scripts, binaries | None |

Commands, the agent and the rule are parts for Cursor. The connection and the skills are for both.

| Skill | For |
| --- | --- |
| `microsoft-ads` | The place to start: one question, a first look, the one thing to do first |
| `microsoft-ads-audit` | Whole account check |
| `microsoft-ads-search-terms` | Searches to block, partner sites |
| `microsoft-ads-optimize` | Budgets and bids |
| `microsoft-ads-keyword-research` | Keywords to add |
| `microsoft-ads-launch-campaign` | New Search campaign |
| `microsoft-ads-ad-copy` | New ad text |
| `microsoft-ads-google-import` | Campaigns copied from Google Ads |
| `microsoft-ads-uet-tracking` | UET tag and conversion goals |
| `microsoft-ads-reporting` | Weekly or monthly report |
| `microsoft-ads-setup` | Sign in, link the account, help |

## What can change your account

- **Reading comes first.** The skills read, show the numbers and say what they would change.
- **The agent is told to change something only when you ask, to show the old and the new value, and to wait for your yes.** That is an instruction to the agent, not a lock. The lock is your app's own approval step: Cursor asks before it runs a tool unless you let it run tools by itself, and Grok Bot shows an approval card when an action needs your OK. Keep that on for PaidSync.
- **Previews.** Most change tools on this server can run first as a preview that changes nothing. Some have none and act on the first call: switching a campaign on or off. The agent is told to say exactly what will change before it calls one of those.
- **Pausing, removing and disabling** are refused by PaidSync unless the call carries an extra confirmation, which the agent is told to add only after your yes.
- **New campaigns are created paused unless you ask for them live.**
- **No payments.** PaidSync changes campaign settings, and budgets and bids change what you spend. It never charges a card or pays anyone. Billing stays between you and Microsoft.

## Access and data

- One address: `https://mcp.paidsync.ai/mcp/microsoft-ads`. No local server and no other host.
- You sign in in the browser. Microsoft Ads is linked on Microsoft's own screen. No key, token or password goes into the plugin, your settings or the chat.
- Nothing runs on your machine: skills, commands, the rule and the agent are plain text.
- Disconnect Microsoft Ads in the PaidSync dashboard at any time.

[Security](https://paidsync.ai/security) · [Privacy](https://paidsync.ai/privacy) · [Terms](https://paidsync.ai/terms) · [SECURITY.md](SECURITY.md) · [Test path for reviewers](REVIEW.md)

## Help

- Guides: https://paidsync.ai/docs
- Support: support@paidsync.ai
- All platforms in one plugin: https://github.com/PaidSync/paidsync-skill

PaidSync is an independent product, not made, sponsored or endorsed by Microsoft. Microsoft Advertising and Bing are trademarks of Microsoft Corporation. The names are used here only to say what the plugin works with.

## License

MIT. See [LICENSE](LICENSE).
