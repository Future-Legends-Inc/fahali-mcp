# Installing Fahali MCP Server (Cline & AI Coding Agents)

Fahali is a remote **Streamable HTTP** MCP server (no local build or Node runtime required).

## Option 1: Streamlined 8-Tool Core Surface (Recommended)
Add this entry to your MCP configuration (`cline_mcp_settings.json` / `mcp.json`):

```json
{
  "mcpServers": {
    "fahali": {
      "url": "https://mcp.fahaliai.com/mcp/core"
    }
  }
}
```

On first connect, complete OAuth 2.1 or pass `Authorization: Bearer <YOUR_FAHALI_API_KEY>` (get a free 100 calls/day key at https://app.fahaliai.com/developer).

## Option 2: Zero-Signup Keyless Sandbox (10 calls/day per IP)
Test immediately with zero authentication on `fahali_get_market_decision`, `fahali_get_symbol_decision`, and `fahali_get_lead_time`:

```json
{
  "mcpServers": {
    "fahali-sandbox": {
      "url": "https://mcp.fahaliai.com/mcp/sandbox"
    }
  }
}
```

## Option 3: Full Specialist Catalog
Use `https://mcp.fahaliai.com/mcp/advanced` if you need all audit and specialist tools listed in `tools/list`.
