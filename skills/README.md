# OpenClaw Skills

[← Back to main list](../README.md)

**Skills** are modular capabilities for an OpenClaw agent, stored as a directory containing a `SKILL.md` file (YAML frontmatter + Markdown instructions). No SDK, compilation, or special runtime is required — a skill simply *teaches the agent a repeatable way to do something*. Every skill published on [ClawHub](https://clawhub.ai) is also an MCP server.

> **Sources:** [Skills (docs)](https://docs.openclaw.ai/tools/skills), [Creating skills (docs)](https://docs.openclaw.ai/tools/creating-skills), [Skills config (docs)](https://docs.openclaw.ai/tools/skills-config), [LumaDock build guide](https://lumadock.com/tutorials/build-custom-openclaw-skills), [DigitalOcean — what are skills](https://www.digitalocean.com/resources/articles/what-are-openclaw-skills).

## Contents

- [Where to find skills](#where-to-find-skills)
- [Skill anatomy](#skill-anatomy)
- [Resolution & precedence](#resolution--precedence)
- [Discovery vs. injection](#discovery-vs-injection)
- [Install flow](#install-flow)
- [Installing safely](#installing-safely)
- [Categories](#categories)
- [Top-ranked skills](#top-ranked-skills-community-tested-2026)
- [Build your own](#build-your-own)

## Where to find skills

| Source | Notes |
|---|---|
| [ClawHub](https://clawhub.ai) | Official registry — **13,700+ skills** *(ClawHub, late Feb 2026)*. Vector-embedding search, version history, reviews, VirusTotal badges. |
| [clawskills.sh](https://clawskills.sh) | Curated discovery front-end. |
| [VoltAgent/awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills) | 5,400+ filtered, categorized skills. |

## Skill anatomy

A skill is just a folder with a `SKILL.md`. Group folders are organizational only — the skill is named by its frontmatter, so `name: hello-world` is invoked as `/hello-world`.

```mermaid
graph TD
    DIR["skills/hello-world/"] --> MD["SKILL.md"]
    MD --> FM["YAML frontmatter<br/>name · description · (when-to-use)"]
    MD --> BODY["Markdown instructions<br/>(how the agent performs the task)"]
    DIR -. optional .-> EXTRA["helper files / scripts / assets"]
```

Minimal `SKILL.md`:

```markdown
---
name: hello-world
description: A simple skill that says hello.
---

When the user asks for a greeting, respond warmly and include their name
if you know it. Keep it to one sentence.
```

Plugins can ship skills by listing `skills` directories in `openclaw.plugin.json` (paths relative to the plugin root). Plugin skills load when the plugin is enabled and follow the normal precedence rules.

## Resolution & precedence

Roots are searched **in order**; first match wins. Workspace beats managed beats bundled.

```mermaid
flowchart TD
    S["Resolve /name"] --> W1["&lt;workspace&gt;/skills"]
    W1 -- miss --> W2["&lt;workspace&gt;/.agents/skills"]
    W2 -- miss --> H1["~/.agents/skills"]
    H1 -- miss --> H2["~/.openclaw/skills (managed/local)"]
    H2 -- miss --> B["bundled skills"]
    B -- miss --> EX["skills.load.extraDirs"]
    W1 -- hit --> USE["Use skill"]
    W2 -- hit --> USE
    H1 -- hit --> USE
    H2 -- hit --> USE
    B -- hit --> USE
    EX -- hit --> USE
```

| Scope | Location | Visible to |
|---|---|---|
| Per-agent / workspace | `<workspace>/skills` | That agent only |
| Shared / managed (`--global`) | `~/.openclaw/skills` | All local agents (unless an allowlist narrows it) |
| Bundled | ships with OpenClaw | All agents |

## Discovery vs. injection

OpenClaw **discovers** every available skill, but does **not** inject them all into every prompt — only the skill(s) relevant to the current turn are injected, protecting latency, cost, and model quality.

```mermaid
flowchart LR
    ALL["All discovered skills"] --> SEL{"Relevant to this turn?"}
    SEL -- yes --> INJ["Inject into system prompt"]
    SEL -- no --> SKIP["Left out (still discoverable)"]
    INJ --> MODEL["→ Model"]
```

## Install flow

```mermaid
flowchart LR
    F["Find on ClawHub"] --> SCAN{"VirusTotal badge?"}
    SCAN -- no --> CAUTION["Review source carefully / sandbox"]
    SCAN -- yes --> INST["openclaw skills install &lt;name&gt;<br/>(--global for shared)"]
    CAUTION --> INST
    INST --> AUDIT["openclaw security audit --fix"]
    AUDIT --> USE["/name available to agent"]
```

> `openclaw skills install` defaults to the **active workspace** `skills/`. Add `--global` to install into `~/.openclaw/skills` (shared with all local agents).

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

## Top-ranked skills (community-tested, 2026)

| Skill | Category | Why it ranks |
|---|---|---|
| GOG / Google Workspace | Productivity | One integration for the whole Google suite. |
| Browser / Web automation | Automation | The workhorse — browse, extract, act. |
| Exa Search | Research | High-quality semantic search. |
| Notion | Knowledge | Living knowledge base. |
| knowledge-base | Knowledge | URL/PDF/tweet/YouTube ingestion + semantic recall. |
| Self-Improving Agent | Meta | Auto cost/speed tuning. |

**Recommended starter set:** Google Workspace + Notion + Exa Search + Self-Improving Agent.

## Build your own

```mermaid
flowchart LR
    A["mkdir skills/my-skill"] --> B["write SKILL.md<br/>(frontmatter + instructions)"]
    B --> C["test: /my-skill in chat"]
    C --> D{"Reusable?"}
    D -- yes --> E["move to ~/.openclaw/skills (--global)<br/>or publish to ClawHub"]
    D -- no --> F["keep per-workspace"]
```

See the official [Creating skills](https://docs.openclaw.ai/tools/creating-skills) guide and the [agent-skills](https://github.com/openclaw/agent-skills) canonical examples.
