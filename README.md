# DeepSearch MCP Server

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-tools.deepsearch%2Fdeepsearch-blue)](https://registry.modelcontextprotocol.io/v0/servers?search=tools.deepsearch)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

Remote Model Context Protocol (MCP) server for **[DeepSearch](https://deepsearch.tools/)** — run live public people searches directly from **Codex**, **Claude Code**, **Cursor**, **VS Code**, and **Claude Desktop**.

- **Website:** https://deepsearch.tools/
- **Interactive MCP Docs & API Key Console:** https://deepsearch.tools/mcp
- **Remote MCP Endpoint (Streamable HTTP):** `https://deepsearch.tools/api/mcp`
- **A2A Agent Card:** https://deepsearch.tools/.well-known/agent-card.json

> **Note:** This repository contains documentation and the MCP Registry manifest (`server.json`) for the hosted remote MCP endpoint. No local installation or server hosting is required.

---

## Quick Start

### Free Guest Mode (No Login or API Key Required)
Connect directly to `https://deepsearch.tools/api/mcp` to run up to **10 free candidate searches** (plus unlimited zero-cost celebrity demo lookups).

#### Codex
```bash
codex mcp add deepsearch --url https://deepsearch.tools/api/mcp
```

#### Claude Code
```bash
claude mcp add --transport http deepsearch https://deepsearch.tools/api/mcp
```

#### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "deepsearch": {
      "url": "https://deepsearch.tools/api/mcp"
    }
  }
}
```

#### VS Code (`.vscode/mcp.json`)
```json
{
  "servers": {
    "deepsearch": {
      "type": "http",
      "url": "https://deepsearch.tools/api/mcp"
    }
  }
}
```

---

### Authenticated Mode (Personal API Key — Full Contact Reports)
To unlock full person reports (available email addresses, phone numbers, work/education history, and social profiles) with a paid plan, generate your personal Bearer token (`dsk_live_...`) at **[deepsearch.tools/mcp](https://deepsearch.tools/mcp)**.

#### Codex (`~/.codex/config.toml`)
```toml
[mcp_servers.deepsearch]
url = "https://deepsearch.tools/api/mcp"
bearer_token_env_var = "DEEPSEARCH_API_KEY"
```

#### Claude Code
```bash
claude mcp add --transport http deepsearch https://deepsearch.tools/api/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

---

## Available Tools

| Tool | Description | Auth / Quota |
| :--- | :--- | :--- |
| **`deep_search_person`** | Search public profiles by `name` (with optional `location` and `company`). Returns ranked candidate previews, `search_id`, and `candidate_id`. | Free up to 10 guest searches (no key needed), or uses account search credits. |
| **`get_person_report`** | Unlock a full person report for a specific `search_id` and `candidate_id` (contact details, social accounts, background). | Requires a personal API key (`Bearer dsk_live_...`) with an active paid plan. |
| **`get_people_search_guide`** | Retrieve practical public-search workflows for `instagram`, `email`, `public_records`, `scam`, or `digital_footprint`. | Free, no login required. |

---

## Privacy & Compliance

DeepSearch surfaces publicly accessible online information for personal research and verification. It is **not** a consumer reporting agency under the FCRA and must not be used for employment, tenant screening, credit, or insurance decisions. To request removal of public records, visit [deepsearch.tools/remove-me](https://deepsearch.tools/remove-me).

## License

MIT — see [LICENSE](./LICENSE).
