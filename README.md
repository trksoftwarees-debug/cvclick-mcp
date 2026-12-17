# CVclick MCP server

Public, remote [Model Context Protocol](https://modelcontextprotocol.io) server for [CVclick](https://cvclick.app), a free CV builder made in Spain.

This repository only holds documentation. The server runs at cvclick.app, so there is nothing to install.

- **Endpoint:** `https://cvclick.app/mcp` (Streamable HTTP, no authentication)
- **Server card:** https://cvclick.app/.well-known/mcp/server-card.json
- **REST API (OpenAPI):** https://cvclick.app/openapi.json
- **Docs (Spanish):** https://cvclick.app/desarrolladores

## Tools

| Tool | What it does |
| --- | --- |
| `search_guides` | Search CVclick guides on writing a CV, CVs by job, job search and interviews. |
| `get_guide` | Return a full guide in Markdown from its slug. |
| `list_templates` | List the 14 CV designs, with ATS suitability and a link to each. |
| `recommend_template` | Recommend a design (and an alternative) from sector, experience, photo and how the CV will be sent. |
| `create_cv` | Save a CV draft from data the person provides and return a link where they review, edit and download it for free. Links expire after 7 days. |

Guides are available in 34 languages. Only send real data the person has given you.

## Connect

Claude Code:

```bash
claude mcp add --transport http cvclick https://cvclick.app/mcp
```

Clients configured with JSON:

```json
{
  "mcpServers": {
    "cvclick": { "type": "http", "url": "https://cvclick.app/mcp" }
  }
}
```

Any other client that supports remote MCP servers: add `https://cvclick.app/mcp` as a Streamable HTTP server.

## Contact

hola@cvclick.app
