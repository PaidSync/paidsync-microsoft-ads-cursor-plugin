# Security

## What is in the plugin

- One remote MCP server, `https://mcp.paidsync.ai/mcp/microsoft-ads` (see `mcp.json`), with Microsoft Ads tools only.
- 11 skills, 3 commands, one agent and one rule: plain text instructions.
- No hooks, scripts or binaries, and no keys or tokens.

## Access

You sign in to PaidSync in the browser (OAuth). Microsoft Ads is then linked on Microsoft's own screen, and you can disconnect it in the PaidSync dashboard at any time. Access tokens are stored encrypted by PaidSync and never pass through this plugin.

## Changes

The server has tools that change campaigns, ads, budgets and bids. The plugin tells the agent to make a change only when you ask for it, to show it first and to wait for your yes. That is an instruction, not a technical lock: keep your app's own approval step on for PaidSync tools. Most change tools on this server can run first as a preview that changes nothing. Some have none and act on the first call: switching a campaign on or off. The agent is told to say exactly what will change before it calls one of those. Pausing, removing and disabling need an extra confirmation in the call. PaidSync never charges a card or pays anyone.

More: https://paidsync.ai/security · https://paidsync.ai/privacy · https://paidsync.ai/terms

## Report a problem

Write to support@paidsync.ai. Please do not open a public issue for a security problem.
