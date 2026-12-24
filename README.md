# Fundz MCP Server

[![npm version](https://img.shields.io/npm/v/@fundzwatch/mcp-server.svg)](https://www.npmjs.com/package/@fundzwatch/mcp-server)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Node](https://img.shields.io/node/v/@fundzwatch/mcp-server.svg)](https://www.npmjs.com/package/@fundzwatch/mcp-server)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-fund-z-fundzwatch-mcp-a66e9e32/badge.svg)](https://www.tensorblock.co/mcp/servers/github-fund-z-fundzwatch-mcp-a66e9e32)

### Listed on

[![npm](https://img.shields.io/badge/npm-@fundzwatch/mcp--server-red?logo=npm)](https://www.npmjs.com/package/@fundzwatch/mcp-server)
[![Cline Marketplace](https://img.shields.io/badge/Cline_Marketplace-submitted-yellow)](https://cline.bot)
[![awesome-mcp-servers](https://img.shields.io/badge/awesome--mcp--servers-listed-brightgreen)](https://github.com/punkpeye/awesome-mcp-servers)
[![Glama](https://img.shields.io/badge/Glama-claimed-brightgreen)](https://glama.ai/mcp/servers/Fund-z/fundzwatch-mcp)

The official [Model Context Protocol](https://modelcontextprotocol.io) server for **[Fundz](https://www.fundz.net)**: verified event intelligence on companies, for Claude, Cursor, Windsurf, Cline or any MCP client.

> Formerly listed as FundzWatch. It is the same server, and the package name, config key and `FUNDZWATCH_API_KEY` variable have not changed, so existing installs keep working.

Ask about funding rounds, executive moves, UCC refinancing windows, Form 5500 benefit plans, and scored leads matched to who you sell to.

**7 of the 14 tools work with no API key, no signup, and no account.** Point your agent at the server and it returns live data on the first run, re-scored daily, each row carrying the Fundz page that supports it. The other 7 (scored leads, watchlists, full event feeds) need a Fundz Pro or Strategic plan.

## Hosted assistants (ChatGPT, Claude.ai, Gemini, Grok) — no install

This package is **stdio**: your client spawns it as a local subprocess, which hosted assistants
cannot do. For those, point the client at the **remote endpoint** instead. No key, no signup,
no account:

```
https://mcp.fundz.net
```

Add it as a custom connector / MCP server URL. It speaks Streamable HTTP (protocol `2025-06-18`,
negotiating back to `2024-11-05`) and serves the same seven key-less tools.

Fundz customers can also connect their own account, with their leads and targeting, in ChatGPT and Claude: **[Fundz in Claude](https://app.fundz.net/fundz-in-claude)**.

## Quick Start

### `npx` (Claude Desktop, Cursor, Windsurf, Cline)

No install needed. Add this to your client's MCP config:

```json
{
  "mcpServers": {
    "fundzwatch": {
      "command": "npx",
      "args": ["-y", "@fundzwatch/mcp-server"],
      "env": {
        "FUNDZWATCH_API_KEY": "fundz_test_your_key_here"
      }
    }
  }
}
```

Config file locations for Claude Desktop:
- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`
- **Linux:** `~/.config/Claude/claude_desktop_config.json`

> The `env` block is **optional**. Omit it entirely and the 7 key-less tools still return live data. The keyed tools (scored leads, watchlists, full event feeds) require a Fundz **Pro or Strategic** plan: see **[fundz.net/pricing](https://www.fundz.net/pricing)**.

For Cursor / Windsurf / Cline, use the same block under their MCP settings (the inner `"fundzwatch": { ... }` object).

### Then just ask

- "Which companies raised in the last year **and** are hiring right now?" *(no key)*
- "Show me UCC liens lapsing in the next 12 months in California." *(no key)*
- "Find recently funded companies with a Form 5500 plan and a named carrier." *(no key)*
- "Get my scored leads above 70." *(key)*
- "Track stripe.com and github.com and alert me on new events." *(key)*

## Tools (14)

### No API key required

Top results and the size of the full list, re-scored daily. UCC coverage is California and Colorado.

| Tool | What it answers |
|------|-----------------|
| `get_funded_and_hiring` | Companies funded in the last 12 months **and** actively hiring, scored daily. |
| `get_refinancing_windows` | Companies whose UCC-1 liens lapse within 12 months (Renewal Radar): refinancing windows with a date. |
| `get_stacked_borrowers` | Companies with active secured debt from 2+ distinct lenders: second-position and consolidation targets. |
| `get_benefit_plans_in_play` | Recently funded companies with a DOL Form 5500 plan: renewal timing, headcount-vs-plan gap, incumbent carrier. |
| `get_money_in_motion` | Companies with a recent exec move **and** recent funding: the wealth advisor "money in motion" moment. |
| `get_lender_directory` | Directory of 8,600+ UCC secured parties ranked by filing volume, with lapsing-soon exposure. |
| `get_broker_directory` | Directory of 65,000+ benefits brokers (Form 5500 Schedule A), ranked by filings carried, with commission volume. |

### Require `FUNDZWATCH_API_KEY`

| Tool | What it answers |
|------|-----------------|
| `get_scored_leads` | Sales leads scored against who you sell to, with buying stage and recommended outreach. |
| `get_events` | Real-time business events: funding, acquisitions, exec hires, government contracts, product launches. |
| `get_market_pulse` | Market activity overview: funding totals, acquisitions, exec moves, contracts, launches (7d / 30d). |
| `get_market_brief` | Today's brief on the most important market movements. |
| `manage_watchlist` | Add, remove, or list tracked companies; tracked companies generate new-event alerts. |
| `get_watchlist_events` | Recent events for the companies on your watchlist. |
| `get_usage` | Check your API usage, limits, and current tier. |

## What is Fundz?

[Fundz](https://www.fundz.net) is verified event intelligence on companies: funding rounds (including SEC Form D raises that never get a press release), executive moves, acquisitions, government contracts, product launches, hiring, UCC liens and DOL Form 5500 benefit plans. It tells sales teams, recruiters, advisors, lenders and investors which companies just changed and why that matters to them.

- **Combined lists:** funded and hiring, money in motion, refinancing windows, benefit plans in play.
- **Who finances whom:** lender (8,600+) and broker (65,000+) directories from UCC and Form 5500 filings.
- **Scored leads:** companies scored against who you sell to (Pro or Strategic plan).

The full lists, filters, contacts and daily alerts are in the Fundz app. Plans and prices: **[fundz.net/pricing](https://www.fundz.net/pricing)**. Developer docs: **[API reference](https://app.fundz.net/knowledge/api-references)**.

Fundz was founded in 2015.

## Tutorials

- [Build an SDR Agent with CrewAI + Fundz](https://github.com/Fund-z/fundzwatch-python/blob/main/tutorials/build-ai-sdr-crewai.md)
- [Real-Time Funding Alerts with LangChain + Fundz](https://github.com/Fund-z/fundzwatch-python/blob/main/tutorials/langchain-funding-alerts.md)
- [Turn Claude into Your Business Intelligence Analyst with MCP](https://github.com/Fund-z/fundzwatch-python/blob/main/tutorials/mcp-claude-business-intelligence.md)

## License

MIT
