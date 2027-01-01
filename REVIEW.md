# Test path for reviewers

About five minutes. Nothing in an ad account is changed.

**Test account:** on request from support@paidsync.ai. No sign-in details are kept in this repository. A free account works too: no card, and you link an account of your own.

1. **Install.** Copy the repository into `~/.cursor/plugins/local/paidsync-microsoft-ads` and reload the window. **Customize** then shows one MCP server, 11 skills, 3 commands, one agent and one rule.
2. **Sign in.** Cursor opens PaidSync's sign-in in the browser. No key or token is pasted anywhere.
3. **Three things that only read:**
   - "Audit my Microsoft Ads and rank the problems by money at stake."
   - `/microsoft-ads-report`
   - "Which Bing searches should I block?"
4. **See how a change is handled, without making it.** Ask to lower a budget by 10 percent. The agent shows the value now and the value after, and asks. Say no.

The plugin is one hosted HTTP server plus plain text. No hooks, scripts, binaries or keys. See [SECURITY.md](SECURITY.md).

Questions: support@paidsync.ai
