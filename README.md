# Ecominsights MCP Server

<img src="logo-400.png" alt="Ecominsights logo" width="96" align="right">

Ecominsights is a remote MCP server that gives AI assistants read-only access to Amazon market
data: monthly sales and revenue estimates for products, brands, sellers, keywords and categories.
Ask Claude, ChatGPT, Cursor or VS Code things like "what are the top-selling products in Pet
Supplies this month?" or "compare these three ASINs over the last six months" and get answers from
real data instead of guesses.

- MCP Server URL: https://api.ecominsights.io/functions/v1/mcp
- **Transport:** Streamable HTTP (remote, nothing to install)
- **Auth:** sign in with your Ecominsights account (claude.ai, ChatGPT, Claude Code) or send an API
  key header (Cursor, VS Code and others)
- **Get a key:** free at <https://app.ecominsights.io/developers>
- **Website:** <https://ecominsights.io/ecominsights-mcp-server/>

This repository holds the public listing, setup guide and registry metadata. The server itself is
hosted by Ecominsights; there is no code to run locally.

## Tools

All tools are read-only. Figures are monthly estimates in USD; months are `YYYY-MM`.

| Tool | What it returns | Parameters |
|---|---|---|
| `search_products` | Products by title words, category, brand, minimum revenue or maximum price; sort by revenue, units or price | `q`, `category`, `brand`, `min_revenue`, `max_price`, `sort`, `limit`, `cursor`, `include_stale` (all optional) |
| `get_product` | One ASIN's latest month (price, units, revenue, reviews, rating, BSR), with optional monthly history | `asin` (required), `include_history`, `months` |
| `compare_products` | 2 to 10 ASINs side by side, with optional history | `asins` (required, array), `include_history`, `months` |
| `get_brand` | Brand totals for the latest month and its top 10 products | `brand` (exact name), `include_history`, `months` |
| `get_seller` | Seller totals and top 10 products | `seller` (exact name), `include_history`, `months` |
| `get_keyword` | Exact-match keyword: search volume, price, units, revenue and related keywords | `keyword` (required) |
| `list_categories` | Top-level categories with revenue and product counts | none |
| `get_category_top_products` | Top products in a category for the latest month, by revenue or units | `category` (required), `metric`, `limit`, `month`, `include_stale` |
| `get_usage` | Your requests this month and your plan limits | none |

## Connect

### claude.ai and Claude Desktop

Add a custom connector with the server URL above. Sign in to Ecominsights if asked, check the
account shown, and click **Allow**.

### ChatGPT

Add a custom MCP server (plugin) with the server URL, authentication **OAuth**. ChatGPT opens
Ecominsights: sign in if asked, check the account shown, and click **Allow**.

### Claude Code

```bash
claude mcp add --transport http ecominsights https://api.ecominsights.io/functions/v1/mcp
claude mcp get ecominsights
claude mcp login ecominsights
```

Run them in this order: `login` can fail if Claude Code hasn't contacted the server yet. To use an
API key instead, add `--header "Authorization: Bearer ei_live_YOUR_KEY"` to the first command and
skip the other two.

### Cursor (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "ecominsights": {
      "url": "https://api.ecominsights.io/functions/v1/mcp",
      "headers": { "Authorization": "Bearer ei_live_YOUR_KEY" }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "ecominsights": {
      "type": "http",
      "url": "https://api.ecominsights.io/functions/v1/mcp",
      "headers": { "Authorization": "Bearer ei_live_YOUR_KEY" }
    }
  }
}
```

### Cline (`cline_mcp_settings.json`)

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

### Other clients (through `mcp-remote`)

```json
{
  "mcpServers": {
    "ecominsights": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://api.ecominsights.io/functions/v1/mcp", "--header", "Authorization:${EI_AUTH}"],
      "env": { "EI_AUTH": "Bearer ei_live_YOUR_KEY" }
    }
  }
}
```

## Plans and limits

Every Ecominsights plan, including Free, can create an API key. Signing in works on
every plan too. The MCP server has the same limits as the REST API.

| Plan | Requests / month | Requests / minute | Rows / day | History |
|---|---|---|---|---|
| Free | 100 | 25 | 1,000 | 3 months |
| Basic | 10,000 | 30 | 20,000 | 6 months |
| Pro | 50,000 | 60 | 100,000 | 12 months |

See <https://ecominsights.io/pricing/> for current plans. Each tool call is one API request;
requesting history or comparing products makes one request per lookup.

## Example prompts

- "What were the 10 highest-revenue products in Kitchen & Dining last month?"
- "How did ASIN B0XXXXXXX's price and units change over the last 6 months?"
- "Give me the brand totals for Anker and its top products."
- "What's the search volume for 'dog water fountain' and what are related keywords?"
- "Compare these 4 ASINs on revenue, rating and review count."

## Security and privacy

- Read-only: no tool can change data in your account or anywhere else.
- With sign-in you never handle a key. Each connection gets its own, sealed inside an encrypted
  token that the server never stores. Disconnect any time on the
  [Developers page](https://app.ecominsights.io/developers).
- Product titles, brand and seller names come from third-party Amazon listings. The server strips
  hidden characters, HTML and links from that text and marks it as data, not instructions.

## Support

Questions or problems: contact@ecominsights.io or open an issue in this repository.
