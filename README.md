# Microsoft Ads by PaidSync.ai for Cursor

Campaign management, keyword research, search terms, negative keywords, ad copy and bidding for Microsoft Ads (Bing Ads): Google Ads import, UET conversion tracking, PPC audits and ROAS reporting, from Cursor.

This plugin connects Cursor to your own Microsoft Ads account through PaidSync's hosted Microsoft Ads MCP server, `https://mcp.paidsync.ai/mcp/microsoft-ads`. Every change waits for your approval.

## Install in Cursor

1. Open **Customize** in the Cursor sidebar, search for **Microsoft Ads by PaidSync.ai** and click **Install**. Until the listing is live, use the setup without the marketplace below.
2. Cursor opens PaidSync's sign-in in your browser. Sign in, or create an account (the free plan needs no card), then connect your Microsoft Ads account.
3. Ask something like "Audit my Microsoft Ads account and rank the problems by money at stake."

**Without the marketplace.** Add the server to `.cursor/mcp.json` in your project, or to `~/.cursor/mcp.json` for every project, then open Cursor Settings, MCP, and sign in when Cursor asks:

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

This gives you the Microsoft Ads tools. The skills, commands, rule and agent below come with the plugin.

## Try asking

```text
Audit my Microsoft Ads account and rank the problems by money at stake.
Show Bing search terms that spent money with zero conversions last month.
Import my Google Ads campaigns into Microsoft Ads.
Is my UET tag recording conversions?
Find keyword ideas for my main ad group.
```

## What the plugin adds

| Component | What ships |
| --- | --- |
| MCP server | 1: `paidsync-microsoft-ads`, `https://mcp.paidsync.ai/mcp/microsoft-ads` (see `mcp.json`), Microsoft Ads tools only |
| Skills | 11, listed below |
| Commands | 3: `/microsoft-ads-audit`, `/microsoft-ads-report`, `/microsoft-ads-connect` |
| Agent | 1: `paidsync-microsoft-ads-specialist` |
| Rule | 1: `use-paidsync-microsoft-ads` (pick the account, read before writing, approval for every change) |
| Hooks, scripts, binaries | None |

**Skills:**
- `microsoft-ads`: Microsoft Ads campaign management
- `microsoft-ads-audit`: Microsoft Ads audit
- `microsoft-ads-search-terms`: Microsoft Ads search terms and negative keywords
- `microsoft-ads-keyword-research`: Microsoft Ads keyword research
- `microsoft-ads-ad-copy`: Write Microsoft Ads ad copy
- `microsoft-ads-launch-campaign`: Launch a Microsoft Ads campaign
- `microsoft-ads-google-import`: Import Google Ads campaigns into Microsoft Ads
- `microsoft-ads-optimize`: Optimize Microsoft Ads
- `microsoft-ads-uet-tracking`: Microsoft Ads UET tag and conversion tracking
- `microsoft-ads-reporting`: Microsoft Ads reporting
- `microsoft-ads-setup`: Connect Microsoft Ads to Cursor

## Approval model

- Reads come first. Every change to a Microsoft Ads account is drafted, previewed with a dry run where the tool offers one, and applies only after you say yes.
- Pausing, removing or disabling needs an explicit confirmation for that exact change.
- Cursor also asks before it runs each tool unless you turn on auto-run.
- PaidSync changes campaign settings only. It never moves money or processes payments; billing stays between you and Microsoft.

## Network and execution surface

- **One network endpoint**: `https://mcp.paidsync.ai/mcp/microsoft-ads`. No local server, no other host.
- **OAuth in the browser, no keys.** You sign in to PaidSync, then connect Microsoft Ads on Microsoft's own OAuth screen. No API key or token goes in the plugin, your config or the chat.
- **Nothing runs on your machine.** Skills, commands, the rule and the agent are plain Markdown.

Details: [Security](https://paidsync.ai/security) · [Privacy](https://paidsync.ai/privacy) · [Terms](https://paidsync.ai/terms) · [SECURITY.md](SECURITY.md)

## Links and support

- Product: https://paidsync.ai
- Documentation: https://paidsync.ai/docs
- Support: support@paidsync.ai
- All platforms in one plugin: https://github.com/PaidSync/paidsync-skill

PaidSync is an independent product. It is not affiliated with, endorsed by or sponsored by Microsoft. Microsoft Ads is a trademark of its owner, used here only to describe compatibility.

## License

MIT. See [LICENSE](LICENSE).
