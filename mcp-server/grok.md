# Grok and Portal 360: connect Grok to your accounting practice

The business owner must first turn on **Settings, AI connections** in Portal 360.

## Grok on the web

1. Open [Connectors](https://grok.com/connectors), choose **New Connector**, then **Custom**.
2. Paste `https://mcp.portal360.ai/mcp`, and name it Portal 360 if asked.
3. Sign in with your usual Portal 360 login, choose your business, check the permissions, then choose **Allow**.
4. Start a new chat and ask for something in Portal 360.

On Business and Enterprise, a team admin adds Portal 360 first.

## Grok Build

```bash
grok mcp add --transport http portal360 https://mcp.portal360.ai/mcp
```

Open Grok Build, type `/mcps`, choose portal360 and press `i` to sign in.

## Grok Bot

1. Tell the bot: `Add a custom MCP server called portal360 at https://mcp.portal360.ai/mcp`
2. Check the address it shows you, then agree to add it.
3. Choose **Connect** on the card it posts, and sign in.

[Grok's own instructions](https://docs.grok.com/grok/connectors)


---

[What it can and can't do](README.md) · [Portal 360 set-up guide](https://portal360.ai/connect-ai-assistant) · [Get help](https://portal360.ai/help)
