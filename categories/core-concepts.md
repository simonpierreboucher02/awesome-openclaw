# OpenClaw Core Concepts

[← Back to main list](../README.md)

A glossary + mental model for everything else in this list. For the diagrams behind these concepts, see [architectures/](../architectures/README.md).

> **Sources:** [Core Concepts (DeepWiki)](https://deepwiki.com/openclaw/openclaw/1.2-core-concepts), [Session management (docs)](https://docs.openclaw.ai/concepts/session), [Tools overview (docs)](https://docs.openclaw.ai/tools).

## The mental model

```mermaid
graph LR
    CH["Channels"] --> GW["Gateway<br/>(control plane)"]
    GW --> AG["Agent(s)"]
    AG --> SE["Sessions"]
    AG --> SK["Skills / MCP"]
    AG --> TO["Tools"]
    AG --> ME["Memory"]
    AG --> MO["Model provider"]
```

## Glossary

| Term | What it is |
|---|---|
| **Gateway** | The single always-on control-plane process. Owns sessions, channels, events, cron. Default port **18789**. |
| **Agent Runtime** | Runs the AI loop: assemble context → call model → execute tools → persist state. |
| **Agent** | An isolated assistant identity with its own workspace + per-agent sessions. You can run many. |
| **Session** | The conversation-state boundary. Identified by a key; persisted as an append-only **JSONL** transcript. |
| **Channel** | A messaging surface (WhatsApp, Slack…). Implemented as a plugin that registers with the Gateway. |
| **Tool** | A first-class capability: `browser`, `exec`, `read`/`write`, `web_search`, `web_fetch`, `canvas`, `cron`, `sessions`, Discord/Slack actions. |
| **Skill** | A folder with a `SKILL.md` (YAML frontmatter + instructions) that teaches a repeatable task. Also an MCP server on ClawHub. |
| **MCP** | Model Context Protocol — the open standard skills use to expose tools. |
| **Provider** | A pluggable model backend (Anthropic, OpenAI, DeepSeek, Gemini, Grok, Ollama). Swappable at runtime. |
| **Canvas** | Agent-driven visual workspace (A2UI) in a separate process. Default port **18793**. |
| **Node** | A paired companion app (macOS menu-bar, iOS/Android) that exposes short-lived capability URLs. |
| **Sub-agent** | A delegated agent that runs in its own session and returns a summary. |
| **Memory** | Local RAG-lite: SQLite index over your Markdown (`MEMORY.md`, knowledge base). |
| **Persona files** | `IDENTITY.md`, `SOUL.md`, `TOOLS.md` injected into the system prompt. |

## Key files & paths

| Path | Purpose |
|---|---|
| `~/.openclaw/` | Config, memory, API keys. |
| `~/openclaw/workspace` | Files the agent can access. |
| `~/.openclaw/agents/<agentId>/sessions/sessions.json` | Session index. |
| `~/.openclaw/agents/<agentId>/sessions/<sessionId>.jsonl` | Transcript (append-only, auto-repaired). |
| `<workspace>/skills/<name>/SKILL.md` | A per-workspace skill. |
| `~/.openclaw/skills/` | Shared/managed skills (`--global` install). |

## First-class tools

```mermaid
mindmap
  root((Tools))
    Files
      read
      write
    System
      exec
    Web
      web_search
      web_fetch
      browser
    Agent
      canvas
      cron
      sessions
      nodes
    Channels
      Discord actions
      Slack actions
```

## Onboarding flow

```mermaid
flowchart LR
    I["openclaw onboard"] --> M["Pick model provider + key"]
    M --> C["Connect a channel"]
    C --> S["Enable starter skills"]
    S --> G["openclaw gateway (daemon)"]
    G --> D["openclaw doctor (verify)"]
```
