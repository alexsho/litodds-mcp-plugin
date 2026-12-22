# Litodds AI Assistant Plugin (MCP)

Official Model Context Protocol (MCP) plugin for **[Litodds](https://litodds.com)** — automated trading software for Kalshi and Polymarket by Shoham Capital LLC.

One open Streamable HTTP MCP endpoint (`https://litodds.com/mcp`) works across:

- **Grok Bot** (via xAI Plugin Marketplace or custom HTTP MCP server)
- **ChatGPT** (Settings → Connectors → Add custom MCP server)
- **Claude** (Settings → Connectors → Add custom connector)
- **Gemini** (Gemini CLI / MCP HTTP server config)
- **Cursor** (Settings → MCP or `.cursor/mcp.json`)

> **Plan requirement:** Included with **Litodds Standard & Pro** subscriptions. Free accounts receive an upgrade link when calling tools. See [litodds.com/pricing](https://litodds.com/pricing).

## Quick Setup

Add the official remote MCP server URL to your AI assistant:

```json
{
  "mcpServers": {
    "litodds": {
      "type": "http",
      "url": "https://litodds.com/mcp"
    }
  }
}
```

### Authentication

- **OAuth 2.1 with PKCE (recommended):** When your assistant connects to `https://litodds.com/mcp`, it discovers `/.well-known/oauth-protected-resource` and opens the Litodds sign-in & consent page where you choose **Read-only (`read`)** or **Read + Bot Controls (`control`)**.
- **Revocable Plugin Keys:** For clients that prefer a Bearer token header, generate or revoke `lt_mcp_...` keys anytime at [https://litodds.com/connect](https://litodds.com/connect).

Your Kalshi and Polymarket exchange API keys are **never** exposed to AI assistants.

## Tools

| Area | Tools | Scope |
|---|---|---|
| Account & Bots | `get_account`, `list_bots`, `get_bot_status` | `read` / `control` |
| Performance & History | `get_pnl`, `get_recent_trades`, `get_trade_history` | `read` / `control` |
| Live Market Data | `get_market_snapshot` | `read` / `control` |
| Bot Controls | `stop_bot`, `start_bot`, `switch_to_paper`, `go_live`, `get_command_status` | `control` only |

All live-money control actions (`start_bot` on a live bot and `go_live`) enforce a **server-side two-step single-use confirmation token** (60-second expiry) in addition to Litodds's existing safety rules.

## Links

- Official Plugin Page: [https://litodds.com/plugin](https://litodds.com/plugin)
- Manage Keys & OAuth Connections: [https://litodds.com/connect](https://litodds.com/connect)
- Terms of Service: [https://litodds.com/terms](https://litodds.com/terms)
- Privacy Policy: [https://litodds.com/privacy](https://litodds.com/privacy)

## License

Proprietary. Copyright © 2026 Shoham Capital LLC. See [LICENSE](LICENSE).
