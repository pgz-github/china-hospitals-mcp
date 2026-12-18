# Installing China Med Voyage Hospital Directory MCP Server

China Med Voyage is a **hosted, stateless Streamable HTTP MCP server** (`https://www.chinamedvoyage.com/mcp`). No local clone, build step, or API key is required.

## Client Configuration (`mcpServers`)

Add the following entry to your MCP client configuration (Cline, Cursor, Windsurf, or Claude Desktop with remote HTTP support):

```json
{
  "mcpServers": {
    "china-med-voyage": {
      "url": "https://www.chinamedvoyage.com/mcp",
      "type": "streamable-http"
    }
  }
}
```

## Quick Health Verification

```bash
curl -sS -X POST https://www.chinamedvoyage.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"verify","version":"1.0"}}}'
```

## Available Read-Only Tools

1. `search_hospitals` — Filter 108 verified Chinese hospitals across 14 cities by `city`, `specialty`, `direct_billing_only`, and free-text `query`.
2. `get_hospital` — Retrieve a hospital's verified international profile, strong departments, insurance tier, and official source links.
3. `list_cities` — List all 14 covered Chinese cities with hospital counts and direct-billing coverage counts.
4. `get_service_info` — View China Med Voyage's concierge scope and published USD service-fee packages.

Canonical docs: https://www.chinamedvoyage.com/en/mcp-server/
