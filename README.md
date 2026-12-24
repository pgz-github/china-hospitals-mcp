# China Med Voyage — Verified Chinese Hospitals MCP Server

[![Glama MCP connector](https://glama.ai/mcp/connectors/com.chinamedvoyage/hospital-directory/badges/score.svg)](https://glama.ai/mcp/connectors/com.chinamedvoyage/hospital-directory)
[![mcptry](https://mcptry.com/badge/com.chinamedvoyage/hospital-directory)](https://mcptry.com/servers/com.chinamedvoyage/hospital-directory)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/pgz-github/china-hospitals-mcp)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25587230.svg)](https://doi.org/10.5281/zenodo.25587230)

A public, read-only **Model Context Protocol (MCP)** remote server that lets AI assistants search **108 verified hospitals across 14 Chinese cities** by city, medical specialty, and international insurance direct-billing support.

- **Remote Endpoint:** `https://www.chinamedvoyage.com/mcp`
- **Transport:** Streamable HTTP (stateless `POST` JSON-RPC 2.0, MCP `2025-03-26`)
- **Authentication:** None required (public read-only directory)
- **Official Docs:** https://www.chinamedvoyage.com/en/mcp-server/
- **Official MCP Registry:** [`com.chinamedvoyage/hospital-directory@1.0.1`](https://registry.modelcontextprotocol.io/v0/servers?search=chinamedvoyage)

---

## Available Tools (4 Read-Only Tools)

All 4 tools carry `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, and `openWorldHint: false`.

| Tool | Purpose | Key Parameters |
|---|---|---|
| `search_hospitals` | Filter verified hospitals across 14 cities | `city`, `specialty`, `direct_billing_only`, `query`, `limit` |
| `get_hospital` | Get full verified profile of one hospital | `id` (e.g. `pumch-beijing`, `huashan-shanghai`, or name fragment) |
| `list_cities` | List 14 covered cities & direct-billing counts | *(none)* |
| `get_service_info` | Concierge scope & published service-fee packages | *(none)* |

Covered cities: Beijing, Shanghai, Guangzhou, Shenzhen, Zhuhai, Hangzhou, Chengdu, Suzhou, Jinan, Qingdao, Xi'an, Urumqi, Wuhan, and Haikou.

---

## Quick Connect

### Claude Desktop / Cursor / Windsurf / Cline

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

### Verify with `curl`

```bash
curl -sS -X POST https://www.chinamedvoyage.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"curl-test","version":"1.0"}}}'
```

---

## Listed In

- [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=chinamedvoyage)
- [Glama Connector Directory](https://glama.ai/mcp/connectors/com.chinamedvoyage/hospital-directory)
- [mcptry Directory](https://mcptry.com/servers/com.chinamedvoyage/hospital-directory)
- [mcpservers.org Directory](https://mcpservers.org/servers/pgz-github/china-hospitals-mcp)

---

## Scope & Medical Disclaimer

China Med Voyage is a **medical travel concierge and coordination service** (appointment scheduling, bilingual interpreting, accompaniment, and insurance paperwork), **not a hospital or medical provider**. Hospital clinical fees are paid directly by patients to the treating hospital. This MCP server is strictly read-only and does not book appointments, modify records, or provide medical diagnoses or treatment outcome guarantees.

## Related Open Data & Resources

- [China Med Voyage MCP Docs](https://www.chinamedvoyage.com/en/mcp-server/)
- [China Hospitals Directory](https://www.chinamedvoyage.com/en/hospitals/)
- [China Medical Price Index 2026 (CC BY 4.0 Dataset)](https://github.com/pgz-github/china-medical-price-index)
