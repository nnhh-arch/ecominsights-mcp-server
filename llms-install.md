# Installing the Ecominsights MCP server (for AI agents)

The Ecominsights MCP server is remote. There is nothing to clone, build or install.

1. Ask the user for their Ecominsights API key. It starts with `ei_live_`. If they don't have one,
   they can create one for free at https://app.ecominsights.io/developers (every plan, including
   Free, can create a key).
2. Add this server to the MCP settings file, replacing `ei_live_YOUR_KEY` with the user's key:

```json
{
  "mcpServers": {
    "ecominsights": {
      "type": "streamableHttp",
      "url": "https://api.ecominsights.io/functions/v1/mcp",
      "headers": { "Authorization": "Bearer ei_live_YOUR_KEY" }
    }
  }
}
```

3. Check the connection by calling the `get_usage` tool. It returns the user's plan and how many
   requests they have left this month.

Notes:
- Never print or commit the API key.
- All nine tools are read-only.
- A 401 error means the key is missing or wrong; ask the user to check it.
