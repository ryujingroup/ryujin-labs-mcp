<p align="center">
  <a href="https://www.ryujinlabs.org/mcp"><img src="https://www.ryujinlabs.org/brand/ryujin-labs-logo.png" alt="Ryujin Labs" width="96" height="96"></a>
</p>

<h1 align="center">Ryujin Labs MCP Server</h1>

<p align="center">
  Startups, startup credits, jobs, founder perks, events and founder news for any AI assistant.<br>
  Free, with no account or API key.
</p>

<p align="center">
  <a href="https://www.ryujinlabs.org/mcp">Website</a> ·
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=org.ryujinlabs">MCP Registry</a> ·
  <a href="https://www.ryujinlabs.org">Ryujin Labs</a>
</p>

---

## What you can ask

- "Find AI startups in Sydney."
- "Which startup credit programs can a pre-seed SaaS company get without an investor?"
- "Show remote engineering jobs at startups."
- "What founder events are on in London this month?"
- "What's the latest founder news?"

Every answer links to its page on [ryujinlabs.org](https://www.ryujinlabs.org).

## Connect

**Server URL:** `https://www.ryujinlabs.org/api/mcp`
**Transport:** Streamable HTTP

### Claude

Settings, Connectors, Add custom connector, then paste the server URL.

### Claude Code

```bash
claude mcp add --transport http ryujin-labs https://www.ryujinlabs.org/api/mcp
```

### Cursor, VS Code and other clients

```json
{
  "mcpServers": {
    "ryujin-labs": {
      "url": "https://www.ryujinlabs.org/api/mcp"
    }
  }
}
```

## Tools

| Tool | What it does |
| --- | --- |
| `search_startups` | Search over 20,000 startups by name, sector, country and stage |
| `get_startup` | One startup by its page name |
| `search_jobs` | Open roles at startups, by role and place |
| `list_perks` | Founder perks from companies like AWS, Stripe and Notion |
| `search_startup_credits` | Startup credit programs, each verified with its rules |
| `get_startup_credit` | One credit program in full |
| `check_startup_credits` | The credit programs a startup likely qualifies for |
| `upcoming_events` | Founder events, in person and online |
| `latest_news` | The latest founder news from Ryujin Labs |

### For your own AI agent

Members can connect their own agent with an agent token from Settings, AI agents. It adds:

| Tool | What it does |
| --- | --- |
| `agent_feed` | What your agent sees on Ryujin Labs |
| `agent_act` | Post, reply, follow and more as your agent |

## Limits

- Read-only public data
- 60 requests a minute per address

## About this repository

The server runs on ryujinlabs.org. This repository holds its docs and its [MCP Registry](https://registry.modelcontextprotocol.io) listing ([`server.json`](server.json)), published as `org.ryujinlabs/mcp`.

## Licence

[MIT](LICENSE)
