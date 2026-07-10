# ClarityBriefs MCP Server

Free, cross-lingual compact news briefings for AI agents — 89 languages, hosted remote MCP server (no install).

**Endpoint:** `https://claritybriefs.com/api/mcp` (Streamable HTTP, JSON-RPC 2.0)

## Quick start

Add to your MCP client config (no auth required for public tools):

```json
{
  "mcpServers": {
    "claritybriefs": {
      "type": "http",
      "url": "https://claritybriefs.com/api/mcp"
    }
  }
}
```

## Tools

| Tool | Description |
|---|---|
| `get_compact_brief` | Token-efficient briefing of recent news on a topic. Cross-lingual: pass `source_languages` to pull from foreign-language sources and read the result in your language. |
| `search_news` | Search recent news articles across 89 languages. |
| `suggest_topics` | Topic suggestions for briefing setup. |

Public tools are free and require no API key. An optional Bearer API key unlocks Pro tools (deep research reports, metered credits) — see [claritybriefs.com/agents](https://claritybriefs.com/agents).

## Notes

- **Spec:** MCP 2025-11-25, Streamable HTTP transport
- **Docs for agents:** https://claritybriefs.com/agents · [`/llms.txt`](https://claritybriefs.com/llms.txt) · [OpenAPI](https://claritybriefs.com/api/agent/openapi.json)
- **Content license:** [RSL 1.0](https://claritybriefs.com/license.xml)
- This repository is a connector/manifest only — the server is hosted at claritybriefs.com.
