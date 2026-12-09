# Security

## What this plugin contains

- One remote MCP server, `https://mcp.paidsync.ai/mcp/microsoft-ads` (see `mcp.json`), serving Microsoft Ads tools only.
- 11 skills, 3 commands, one agent and one rule: plain Markdown instructions.
- No hooks, no scripts, no binaries, and no API keys or tokens.

## How access works

You sign in to PaidSync in your browser (OAuth). Microsoft Ads is then connected through Microsoft's own OAuth screen, and you can disconnect it at any time from the PaidSync dashboard. Tokens are stored encrypted by PaidSync and never pass through this plugin.

Every change to an ad account is drafted first and applies only after you approve it. PaidSync changes campaign settings only; it never moves money or processes payments.

More: https://paidsync.ai/security · Privacy: https://paidsync.ai/privacy · Terms: https://paidsync.ai/terms

## Reporting a vulnerability

Email support@paidsync.ai with the details. Please do not open a public issue for security reports.
