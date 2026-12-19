# Mappex MCP Server

[![mcptry](https://mcptry.com/badge/ai.mappex/game-design-steam)](https://mcptry.com/servers/ai.mappex/game-design-steam)

Hosted remote Streamable HTTP [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for **Mappex** — the data-backed toolchain for game designers, producers, and studios.

Give Claude Code, Claude Desktop, Cursor, Codex, VS Code, or Devin direct access to 
- Shipped-game design evidence (system-level Steam reviews breakdown, design pillars, mechanic benchmarks, market analytics)
- Game Idea Evaluation & Feature Research tools
- PC publisher portfolios, deal terms, pitch intelligence and watchouts
- Data from Mappex playtest simulator and analytics on your projects

- **Endpoint:** `https://mappex.ai/api/mcp` (Streamable HTTP — no local server required)
- **Docs & Overview:** https://mappex.ai/features/mcp
- **Free Live Example:** [Nine Sols Full Analysis](https://mappex.ai/game/1809540/overview) / [Game Idea Evaluation](https://mappex.ai/blitz/d8cd545d-1fa2-45cf-8362-5439b8072387) / [Feature Research](https://mappex.ai/slice/416f5868-1537-47fe-baa1-a6c04083cbc9/overview)
- **Pricing:** New verified accounts start with **40 free trial credits** (40 MCP data calls). After that, 1 USD per 100 successful data calls (1 credit each). Setup, status checks, drafts, and previously purchased results are free.

## Quick Setup (30 seconds)

1. Create an API key at [mappex.ai/integrations/mcp](https://mappex.ai/integrations/mcp).
2. Add the remote HTTP endpoint in your client:

**Claude Code**
```bash
claude mcp add --transport http mappex "https://mappex.ai/api/mcp?api_key=YOUR_API_KEY"
```

**Codex CLI**
```bash
codex mcp add mappex --url "https://mappex.ai/api/mcp?api_key=YOUR_API_KEY"
```

**Cursor / Claude Desktop / VS Code / Windsurf (`mcp.json`)**
```json
{
  "mcpServers": {
    "mappex": {
      "url": "https://mappex.ai/api/mcp?api_key=YOUR_API_KEY"
    }
  }
}
```

3. Verify the connection with a free `get_mcp_status` call.
