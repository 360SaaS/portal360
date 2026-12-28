# Connect Cursor, VS Code or another MCP app to Portal 360

The business owner must first turn on **Settings, AI connections** in Portal 360.

We have not tested Cursor or VS Code ourselves yet. If one gives you trouble, please open an issue.

## Settings file

Many apps read this format. Save [mcp.json](mcp.json) where your app looks for it: `.mcp.json` in the project folder for VS Code, or `.cursor/mcp.json` for Cursor. If the file already exists, add only the `portal360` part.

```json
{
  "mcpServers": {
    "portal360": {
      "type": "http",
      "url": "https://mcp.portal360.ai/mcp"
    }
  }
}
```

Your app should open a browser window to sign in. There is no key or password to put in the file.

## Technical details

| | |
|---|---|
| Address | `https://mcp.portal360.ai/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth, authorization code with PKCE (S256) |
| App registration | Dynamic client registration |
| Permissions | `mcp:read`, `mcp:write` |
| Return address | `https`, or `http` on your own computer |
| Discovery | `https://mcp.portal360.ai/.well-known/oauth-protected-resource/mcp` |

Every change takes two calls: the tool returns a preview, then `confirm_change` saves it. For apps you build yourself, see the [developer API](https://portal360.ai/integrations/developer-api).


---

[What it can and can't do](README.md) · [Portal 360 set-up guide](https://portal360.ai/connect-ai-assistant) · [Get help](https://portal360.ai/help)
