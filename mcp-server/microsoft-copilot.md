# Copilot and Portal 360: connect Microsoft Copilot to your accounting practice

The business owner must first turn on **Settings, AI connections** in Portal 360.

## Microsoft 365 Copilot

You need a work account with a Microsoft 365 Copilot licence that includes Cowork. Portal 360 is not in Microsoft's store, so you add it from a file.

1. [Download the plugin](https://au1.portal360.ai/downloads/portal360-copilot-plugin.zip) and leave it as a zip file. It holds no passwords and no client information.
2. In [Microsoft 365 Copilot](https://m365.cloud.microsoft), open **Plugins**, then **Cowork**.
3. Choose **Add**, then **Upload**, and pick the file.
4. When it asks who can use it, choose **Only you**, then **Publish**.
5. Start a new Cowork chat and ask: What is on my day in Portal 360?
6. When Copilot asks to connect, choose **Connect**. Sign in with your usual Portal 360 login, choose your business, check the permissions, then choose **Allow**.
7. Go back to the chat and ask again.

If your settings don't let you upload it, ask your Microsoft admin.

## Copilot Studio

You need Copilot Studio and its own Copilot Credits. Without credits, the agent connects but can't answer.

1. In [Copilot Studio](https://copilotstudio.microsoft.com), create an agent, or open one you have. Stay on the **Build** tab.
2. Beside **Tools**, press the plus button, then **Add**, then **Model Context Protocol (MCP)**.
3. Name it Portal 360, write a short description and paste `https://mcp.portal360.ai/mcp` as the server URL.
4. Choose **OAuth 2.0**, leave the type on **Dynamic (with discovery)**, then press **Add**.
5. Press **Create**. Sign in with your usual Portal 360 login, choose your business, check the permissions, then choose **Allow**.
6. When you see a green tick, press **Add**, then **Save**.
7. Before you share the agent, keep each person signing in as themselves, and share it with staff only.

[Copilot Studio's own instructions](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent)


---

[What it can and can't do](README.md) · [Portal 360 set-up guide](https://portal360.ai/connect-ai-assistant) · [Get help](https://portal360.ai/help)
