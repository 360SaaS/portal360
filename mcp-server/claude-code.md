# Connect Claude Code to Portal 360

The business owner must first turn on **Settings, AI connections** in Portal 360.

## Install the plugin

This repository is a Claude Code plugin marketplace. In your terminal:

```bash
claude plugin marketplace add 360SaaS/portal360
claude plugin install portal360@portal360
```

Then start Claude Code, type `/mcp`, choose the Portal 360 server and sign in. Sign in with your usual Portal 360 login, choose your business, check the permissions, then choose **Allow**.

## Or add only the server

```bash
claude mcp add --transport http portal360 https://mcp.portal360.ai/mcp
```

Then type `/mcp` in Claude Code to sign in.

[Claude Code's own instructions](https://code.claude.com/docs/en/mcp)


---

[What it can and can't do](README.md) · [Portal 360 set-up guide](https://portal360.ai/connect-ai-assistant) · [Get help](https://portal360.ai/help)
