# OpenClaw MCP Servers

[← Back to main list](../README.md)

OpenClaw speaks the **Model Context Protocol (MCP)** — an open standard that lets agents talk to external services and APIs. MCP servers are **portable**: they also work with Claude Desktop, Cursor, VS Code, and any MCP-compatible host. On ClawHub, **every skill is also an MCP server**.

> ClawHub hosts **3,200+ MCP skills** across dozens of categories *(ClawHub, Feb 2026)*.

## Tooling

| Tool | Description | Link |
|---|---|---|
| **MCP (official CLI guide)** | How OpenClaw discovers and uses MCP servers. | [docs.openclaw.ai/cli/mcp](https://docs.openclaw.ai/cli/mcp) |
| **mcporter** | Install & manage MCP servers; TypeScript MCP wrapper. | [mcporter.sh](https://mcporter.sh) |
| **McPorter guide** | Step-by-step install/management walkthrough. | [openclawlaunch.com](https://openclawlaunch.com/guides/openclaw-mcporter) |
| **acpx** | Agent Client Protocol CLI client. | [acpx.sh](https://acpx.sh) |
| **plugin-inspector** | Test MCP/plugin compatibility. | [repo](https://github.com/openclaw/plugin-inspector) |

## Categories

| Category | Examples of what it connects |
|---|---|
| **Database MCP** | Postgres, MySQL, SQLite, warehouses (NL-SQL). |
| **Search MCP** | Exa, web search, vector search. |
| **Browser MCP** | Headless browser automation, scraping. |
| **Cloud MCP** | AWS/GCP/Azure resources & APIs. |
| **Filesystem MCP** | Bounded local file access (see `fs-safe`). |
| **Financial MCP** | Market data, accounting, payments. |
| **Productivity MCP** | Google Workspace, Notion, calendars. |

## Setup guides

- [OpenClaw MCP Setup — step by step](https://fast.io/resources/openclaw-mcp-setup/)
- [Best OpenClaw MCP integrations](https://fast.io/resources/best-openclaw-mcp-integrations/)
- [OpenClaw + MCP — protocol skills guide](https://openclawlaunch.com/guides/openclaw-mcp)

## Security note

MCP servers execute with your agent's privileges. Apply the same vetting as [skills](../skills/README.md): prefer scanned servers, restrict scope, and isolate secrets.
