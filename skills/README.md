# OpenClaw Skills

[← Back to main list](../README.md)

**Skills** are modular capabilities for an OpenClaw agent, stored as a directory containing a `SKILL.md` metadata + instruction file. They can be **bundled** with OpenClaw, installed **globally**, or kept **per-workspace** (workspace skills take precedence). Every skill published on [ClawHub](https://clawhub.ai) is also an MCP server.

## Where to find skills

| Source | Notes |
|---|---|
| [ClawHub](https://clawhub.ai) | Official registry — **13,700+ skills** *(ClawHub, late Feb 2026)*. Vector-embedding search, version history, reviews, VirusTotal badges. |
| [clawskills.sh](https://clawskills.sh) | Curated discovery front-end. |
| [VoltAgent/awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills) | 5,400+ filtered, categorized skills. |

## Installing safely

> ⚠️ Skills run with your agent's permissions. After **ClawHavoc** (Jan 2026), always:
> 1. Prefer skills with a **VirusTotal scan badge**.
> 2. Review what the skill reads/writes — especially `MEMORY.md`, `SOUL.md`, and the secrets file.
> 3. Run `openclaw security audit --fix` after installing.
> 4. Use a `basic`/`strict` [sandbox](../security/README.md) for untrusted skills.

## Categories

### Productivity
- **GOG (Google Workspace)** — Gmail, Calendar, Drive, Docs, Sheets, Contacts in one skill. Most-downloaded productivity skill.
- **Notion** — read/write Notion as a knowledge base.

### Email
- **Email assistant** — draft replies, categorize, extract action items, handle routine correspondence.

### Calendar
- **Calendar** — schedule, remind, and resolve conflicts across Google Calendar / Outlook.

### CRM
- **CRM/contacts** — enrich and log contact interactions (see also `clawdex`).

### Finance
- **Finance/markets** — financial data lookups and reporting (Financial MCP category).

### Research
- **Exa Search** — semantic web search built for research workflows.
- **Web fetch/read** — pull and summarize page content.

### Search
- **web_search** — general web search tool (built-in first-class tool).

### Development
- **clawpatch** — code review & patch automation ([clawpatch.ai](https://clawpatch.ai)).
- **GitHub skills** — issues/PRs via `gitcrawl` and Octopool auth relay.

### Databases
- **NL-SQL / database** — natural-language → SQL → readable results.

### Automation
- **Browser / Web automation** — browse, extract, fill forms, screenshot. The most-used skill of 2026.
- **cron** — scheduled jobs (built-in tool).

### Social Media
- **Twitch / Discord / Telegram actions** — post and respond on social channels.

### Meta / self-optimization
- **Self-Improving Agent** — automatically optimizes cost and speed of your workflows.

## Recommended starter set

**Google Workspace + Notion + Exa Search + Self-Improving Agent** — covers the highest-frequency time-sinks (inbox, knowledge, research, and ongoing cost/speed optimization).

## Building your own skill

A minimal skill is a folder with a `SKILL.md`:

```
my-skill/
└── SKILL.md   # metadata (name, description, when-to-use) + tool instructions
```

See the official [docs](https://docs.openclaw.ai) and the [agent-skills](https://github.com/openclaw/agent-skills) canonical examples.
