<div align="center">

# Awesome OpenClaw [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

🦞 **The definitive, continuously-maintained ecosystem map of [OpenClaw](https://openclaw.ai)** — the open-source personal AI assistant you run on your own devices.

[![Awesome](https://img.shields.io/badge/Awesome-OpenClaw-7B2D26?logo=awesomelists&logoColor=white)](https://awesome.re)
[![OpenClaw Ecosystem](https://img.shields.io/badge/OpenClaw-Ecosystem-D94F2A)](https://openclaw.ai/ecosystem/)
[![Maintained](https://img.shields.io/badge/Maintained-yes-brightgreen)](#maintenance)
[![Community Driven](https://img.shields.io/badge/Community-Driven-blueviolet)](CONTRIBUTING.md)
[![Enterprise Ready](https://img.shields.io/badge/Enterprise-Ready-0A66C2)](#openclaw-business-use-cases)
[![Agent Ready](https://img.shields.io/badge/Agent-Ready-success)](#openclaw-skills)
[![Weekly Updated](https://img.shields.io/badge/Updated-Weekly-informational)](.github/workflows/maintenance.yml)
[![License: CC0](https://img.shields.io/badge/License-CC0%201.0-lightgrey)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](CONTRIBUTING.md)

</div>

> **What is OpenClaw?** A free and open-source autonomous AI agent that runs **locally** on your own hardware and talks to you on the messaging channels you already use (WhatsApp, Telegram, Discord, Signal, Slack, iMessage and 20+ more). It connects to the model of your choice (Claude, GPT, DeepSeek, or local models), remembers context across conversations, and can actually *do things* on your machine — browse the web, run commands, manage files, automate workflows. Created by Peter Steinberger (founder of PSPDFKit); MIT-licensed; stewarded by a non-profit foundation. The lobster way. 🦞

---

## 📌 About This List

This repository aims to be the **largest, most accurate, and best-organized directory** of the OpenClaw ecosystem on the internet. Every entry links to a **real, verifiable resource**. Where a count or statistic is given, it is dated and sourced — we do not invent numbers.

> **Honesty note on scale:** OpenClaw's public skill registry ([ClawHub](https://clawhub.ai)) alone hosts **13,700+ community skills** *(source: ClawHub, late Feb 2026)*. Rather than copy-paste thousands of auto-generated entries, this list curates the **federation projects, official components, top-ranked skills, deployment paths, and learning resources** by hand, and points you to the registries and other awesome lists for exhaustive, machine-maintained coverage. Quality over inflated link counts.

If you maintain an OpenClaw project, **[add it via PR](CONTRIBUTING.md)**.

---

## Contents

- [OpenClaw at a Glance](#openclaw-at-a-glance)
- [Ecosystem Map](#-ecosystem-map)
- [How OpenClaw Works](#how-openclaw-works)
- [Quick Start](#quick-start)
- [Core Concepts](#core-concepts)
- [OpenClaw Core](#openclaw-core)
- [Official Federation Projects](#official-federation-projects)
- [Model Providers](#model-providers)
- [OpenClaw Skills](#openclaw-skills)
- [OpenClaw MCP Servers](#openclaw-mcp-servers)
- [OpenClaw Deployments](#openclaw-deployments)
- [OpenClaw Hardware](#openclaw-hardware)
- [OpenClaw Integrations (Channels)](#openclaw-integrations-channels)
- [OpenClaw Knowledge & Memory Systems](#openclaw-knowledge--memory-systems)
- [OpenClaw Security](#openclaw-security)
- [Dashboards & Monitoring](#dashboards--monitoring)
- [OpenClaw Workflows](#openclaw-workflows)
- [OpenClaw Business Use Cases](#openclaw-business-use-cases)
- [Developer Ecosystem](#developer-ecosystem)
- [OpenClaw Research](#openclaw-research)
- [Learning Resources](#learning-resources)
- [Other Awesome Lists](#other-awesome-lists)
- [Quality Score](#openclaw-quality-score)
- [Contributing](#contributing)
- [Maintenance](#maintenance)

---

## OpenClaw at a Glance

| | |
|---|---|
| **Project** | OpenClaw (formerly *Clawdbot* → *Moltbot* → *OpenClaw*) |
| **What** | Local-first autonomous AI agent with a messaging-first UX |
| **Creator** | Peter Steinberger (founder of PSPDFKit) |
| **License** | MIT |
| **Languages** | TypeScript + Swift |
| **Repository** | [github.com/openclaw/openclaw](https://github.com/openclaw/openclaw) |
| **Website / Docs** | [openclaw.ai](https://openclaw.ai) · [docs.openclaw.ai](https://docs.openclaw.ai) |
| **Skill registry** | [ClawHub](https://clawhub.ai) |
| **Governance** | Non-profit foundation (announced Feb 2026) |

### A short history

- **2025-11-24** — Released as **Clawdbot** (derived from "Clawd", a nod to Anthropic's Claude).
- **2026-01-27** — Renamed **Moltbot** after trademark complaints from Anthropic.
- **2026-01-30** — Renamed **OpenClaw** ("Moltbot never quite rolled off the tongue").
- **2026-02-14** — Steinberger joins OpenAI; a non-profit foundation is announced to keep OpenClaw open and independent.

> ⭐ Adoption was explosive — tens of thousands of GitHub stars within days of launch, with the community calling it "the closest thing to JARVIS." (Star counts move fast; check the [repo](https://github.com/openclaw/openclaw) for the live number.)

---

## 🗺 Ecosystem Map

```mermaid
graph TD
    U["You — on WhatsApp / Telegram / Discord / Signal / Slack / iMessage …"]
    subgraph OpenClaw["OpenClaw (local-first)"]
        GW["Gateway<br/>WebSocket control plane<br/>sessions · channels · events"]
        RT["Agent Runtime<br/>context · model loop · tool calls · memory"]
        CV["Canvas<br/>A2UI visual workspace<br/>(isolated process)"]
        TOOLS["Tools<br/>browser · exec · read/write<br/>web_search · web_fetch · cron"]
        MEM["Memory<br/>local SQLite RAG-lite index"]
    end
    LLM["Model provider<br/>Claude · GPT · DeepSeek · local"]
    HUB["ClawHub<br/>skills + plugins registry<br/>(each skill = an MCP server)"]

    U <--> GW
    GW --> RT
    RT --> TOOLS
    RT --> CV
    RT --> MEM
    RT <--> LLM
    RT <--> HUB
```

> More diagrams: [architectures/](architectures/) — **17 charts** covering ports, the execution pipeline, sessions, providers, sub-agents, cron, Canvas, nodes, skill precedence, security, and deployment.

---

## How OpenClaw Works

OpenClaw is a **hub-and-spoke** system. One always-on **Gateway** (default port `18789`) is the control plane between every channel and the **Agent Runtime**, which runs the AI loop. **Canvas** runs in a separate process (default port `18793`) for isolation.

```mermaid
flowchart TD
    A["Channel adapter receives message"] --> B["Gateway routes to (or creates) session"]
    B --> C["Assemble system prompt<br/>IDENTITY.md · SOUL.md · TOOLS.md<br/>+ relevant skills + memory"]
    C --> D["Pi Agent: context + tool registry"]
    D --> E["Model streams response"]
    E --> F{"Tool call?"}
    F -- yes --> G["Policy chain<br/>(sandbox · allow/deny · scope)"]
    G --> H["Execute tool<br/>browser · exec · fetch · canvas · cron …"]
    H --> I["Result back to model"]
    I --> E
    F -- no --> J["Stream answer to channel"]
    J --> K["Append to session JSONL"]
```

**Key runtime facts** (documented defaults, Feb 2026 — all configurable):

| Concept | Detail |
|---|---|
| Gateway port | `18789` — WebSocket RPC + HTTP APIs (incl. **OpenAI-compatible** endpoints) + Control UI |
| Canvas port | `18793` — separate process; agent-writable A2UI content |
| Sessions | Owned by Gateway; append-only JSONL at `~/.openclaw/agents/<id>/sessions/` |
| Cron | Runs **inside** the Gateway — no Gateway, no scheduled jobs |
| Sub-agents | Run in their own session, return a **summary**, keep main chat responsive |
| Skill injection | Skills are *discovered* but only the **relevant** ones are injected per turn |

> Full breakdown with 17 diagrams: [architectures/README.md](architectures/README.md) · concept glossary: [Core Concepts](#core-concepts).

---

## Quick Start

```bash
# 1. Install (Node 20+). Also available via Homebrew / Docker / Nix.
npm install -g openclaw

# 2. Guided setup — pick a model provider + key, connect a channel, enable skills
openclaw onboard

# 3. Run the Gateway (use a daemon for 24/7 cron + channels)
openclaw gateway

# 4. Verify your setup
openclaw doctor
```

**Core CLI:** `openclaw onboard` · `openclaw gateway` · `openclaw agent` · `openclaw pairing` · `openclaw doctor` · `openclaw models set <provider/model>` · `openclaw security audit --fix`

> Deployment options (Docker, Pi, VPS, Nix, Ansible): [deployments/README.md](deployments/README.md). Harden before exposing to a network: [security/README.md](security/README.md).

---

## Core Concepts

| Concept | One-liner |
|---|---|
| **Gateway** | Single always-on control plane (sessions, channels, events, cron). |
| **Agent Runtime** | The AI loop: assemble context → model → tools → persist. |
| **Agent** | An isolated identity with its own workspace + sessions (run many). |
| **Session** | Conversation-state boundary; append-only JSONL transcript. |
| **Channel** | A messaging surface, implemented as a plugin. |
| **Tool** | First-class capability: `browser`, `exec`, `read`/`write`, `web_search`, `web_fetch`, `canvas`, `cron`, `sessions`. |
| **Skill** | A `SKILL.md` folder teaching a repeatable task; also an MCP server. |
| **Provider** | A pluggable, runtime-swappable model backend. |
| **Canvas / A2UI** | Agent-driven visual workspace (separate process). |
| **Node** | A paired companion app (macOS menu-bar, iOS/Android). |
| **Memory** | Local RAG-lite SQLite index over your Markdown. |

> Full glossary, file paths, tool mind-map, and onboarding flow: [categories/core-concepts.md](categories/core-concepts.md).

---

## OpenClaw Core

The first-party building blocks. The repo is a **pnpm monorepo**; the packages below live inside [`openclaw/openclaw`](https://github.com/openclaw/openclaw).

| Component | Description | Link |
|---|---|---|
| **openclaw/openclaw** | Main monorepo: full TypeScript codebase, docs, issues, releases. MIT. | [repo](https://github.com/openclaw/openclaw) |
| **packages/core** | Core framework, provider interfaces, base classes. | [docs](https://docs.openclaw.ai) |
| **packages/gateway** | The control plane — WebSocket server, session management, channel routing. | [gateway docs](https://docs.openclaw.ai/gateway/configuration-reference) |
| **packages/agent** | Agent runtime: RPC mode, tool streaming, block streaming. | [docs](https://docs.openclaw.ai) |
| **packages/cli** | CLI for onboarding, gateway control, and messaging. | [npm](https://www.npmjs.com/package/openclaw) |
| **packages/sdk** | SDK for building custom tools and plugins. | [docs](https://docs.openclaw.ai) |
| **packages/ui** | WebChat interface + Control UI dashboard. | [docs](https://docs.openclaw.ai) |
| **Canvas** | Agent-driven visual workspace; separate server process (default port `18793`) for crash isolation. | [docs](https://docs.openclaw.ai) |
| **Official docs** | The complete manual: install, gateway, security, tools, skills. | [docs.openclaw.ai](https://docs.openclaw.ai) |
| **RFCs** | Design proposals and architecture decisions. | [openclaw/rfcs](https://github.com/openclaw/rfcs) |
| **Homebrew tap** | Official Homebrew formulae. | [openclaw/homebrew-tap](https://github.com/openclaw/homebrew-tap) |

**Official CLI commands:** `openclaw onboard` · `openclaw gateway` · `openclaw agent` · `openclaw pairing` · `openclaw doctor`

---

## Official Federation Projects

OpenClaw is a **federation of ~70 open-source projects** that share a runtime, a protocol, and a sense of humor. Sourced from the [official ecosystem page](https://openclaw.ai/ecosystem/).

### Agents & Services

| Project | Description | Link |
|---|---|---|
| **ClawHub** | Community skill & plugin registry. | [clawhub.ai](https://clawhub.ai) |
| **Lobster** | Workflow shell for composing skills and tools. | [docs](https://docs.openclaw.ai/tools/lobster) |
| **ClawSweeper** | Issue and PR triage bot. | [clawsweeper.bot](https://clawsweeper.bot) |
| **Crabbox** | Disposable development sandbox environments. | [crabbox.sh](https://crabbox.sh) |
| **Octopool** | Shared GitHub authentication relay and cache. | [octopool.dev](https://octopool.dev) |
| **Crabfleet** | Agent fleet management and monitoring. | [crabfleet.ai](https://crabfleet.ai) |
| **ClickClack** | Chat application for agent interaction. | [clickclack.chat](https://clickclack.chat) |

### Local-First Crawlers

| Project | Description | Link |
|---|---|---|
| **discrawl** | Discord archive with search & summaries. | [discrawl.sh](https://discrawl.sh) |
| **gitcrawl** | GitHub issue & PR crawler. | [gitcrawl.sh](https://gitcrawl.sh) |
| **slacrawl** | Slack archive with full-text search. | [repo](https://github.com/openclaw/slacrawl) |
| **wacrawl** | WhatsApp Desktop backup & search. | [repo](https://github.com/steipete/wacrawl) |
| **notcrawl** | Notion crawler to SQLite & Markdown. | [repo](https://github.com/openclaw/notcrawl) |
| **telecrawl** | Telegram message archive. | [repo](https://github.com/openclaw/telecrawl) |
| **graincrawl** | Granola notes local archive. | [repo](https://github.com/openclaw/graincrawl) |
| **crawlkit** | Shared Go infrastructure for crawlers. | [repo](https://github.com/openclaw/crawlkit) |
| **crawlbar** | Menu-bar control for crawler apps. | [repo](https://github.com/openclaw/crawlbar) |

### Agent Infrastructure & SDKs

| Project | Description | Link |
|---|---|---|
| **mcporter** | TypeScript MCP wrapper — install & manage MCP servers. | [mcporter.sh](https://mcporter.sh) |
| **acpx** | Agent Client Protocol CLI client. | [acpx.sh](https://acpx.sh) |
| **Tachikoma** | Unified AI model interface SDK. | [tachikoma.build](https://tachikoma.build) |
| **clawpatch** | Code review and patch automation. | [clawpatch.ai](https://clawpatch.ai) |
| **clawbench** | Agent performance benchmarking suite. | [repo](https://github.com/openclaw/clawbench) |
| **agent-skills** | Shared canonical agent skills. | [repo](https://github.com/openclaw/agent-skills) |
| **plugin-inspector** | Plugin compatibility testing tool. | [repo](https://github.com/openclaw/plugin-inspector) |
| **cookbook** | Example applications and templates. | [repo](https://github.com/openclaw/cookbook) |

### TypeScript Libraries

| Project | Description | Link |
|---|---|---|
| **rastermill** | Image processing for Node agents. | [rastermill.com](https://rastermill.com) |
| **fs-safe** | Bounded filesystem primitives. | [fs-safe.io](https://fs-safe.io) |
| **proxyline** | Process-global proxy routing. | [proxyline.dev](https://proxyline.dev) |
| **libopus-wasm** | WebAssembly audio codec bindings. | [libopus-wasm.dev](https://libopus-wasm.dev) |
| **clawpdf** | PDF parsing and rendering tools. | [clawpdf.dev](https://clawpdf.dev) |

### Native Tools

| Project | Description | Link |
|---|---|---|
| **Peekaboo** | macOS screenshot & UI inspection tool. | [peekaboo.sh](https://peekaboo.sh) |
| **AXorcist** | macOS accessibility framework wrapper. | [axorcist.dev](https://axorcist.dev) |
| **imsg** | Apple Messages CLI interface. | [imsg.sh](https://imsg.sh) |
| **wacli** | WhatsApp command-line interface. | [wacli.sh](https://wacli.sh) |
| **remindctl** | Apple Reminders CLI. | [repo](https://github.com/openclaw/remindctl) |
| **gogcli** | Google Workspace terminal client. | [gogcli.sh](https://gogcli.sh) |
| **spogo** | Spotify terminal interface. | [spogo.sh](https://spogo.sh) |
| **songsee** | Audio spectral analysis tool. | [songsee.sh](https://songsee.sh) |
| **goplaces** | Google Places API CLI. | [goplaces.sh](https://goplaces.sh) |

### Infrastructure, Packaging & Misc

| Project | Description | Link |
|---|---|---|
| **nix-openclaw** | NixOS packages. | [repo](https://github.com/openclaw/nix-openclaw) |
| **clawdinators** | Infrastructure & NixOS modules. | [repo](https://github.com/openclaw/clawdinators) |
| **openclaw-ansible** | Hardened deployment configuration. | [repo](https://github.com/openclaw/openclaw-ansible) |
| **clawgo** | Go-based node implementation. | [repo](https://github.com/openclaw/clawgo) |
| **esp-openclaw-node** | Hardware node for embedded (ESP) systems. | [site](https://openclaw.github.io/esp-openclaw-node/) |
| **openclaw-windows-node** | Windows companion suite. | [repo](https://github.com/openclaw/openclaw-windows-node) |
| **Kova** | Runtime validation laboratory. | [repo](https://github.com/openclaw/Kova) |
| **clawdex** | Contact management tool. | [clawdex.sh](https://clawdex.sh) |
| **multipass** | Message channel testing CLI. | [repo](https://github.com/openclaw/multipass) |
| **casa** | Home-base exposure tool. | [repo](https://github.com/openclaw/casa) |
| **community** | Discord server policies & governance. | [repo](https://github.com/openclaw/community) |

> 📄 Full annotated index in [categories/federation.md](categories/federation.md).

---

## Model Providers

OpenClaw is **model-agnostic** — a provider plugin system lets you register and **swap models at runtime**, and run different models for different tasks.

```mermaid
flowchart TD
    T["Incoming task"] --> C{"Complexity / stakes?"}
    C -- "routine / high-volume" --> CHEAP["Local (Ollama $0) · DeepSeek · Grok mini"]
    C -- "daily assistant" --> MID["Claude Sonnet · GPT mid-tier"]
    C -- "high-stakes" --> TOP["Claude Opus · GPT flagship"]
```

| Provider | Auth | Cost note (2026 list prices — verify!) |
|---|---|---|
| Anthropic (Claude) | API token / Claude CLI | Opus 4.5 ~$15/$75 · Sonnet 4.6 ~$3/$15 per 1M tok |
| OpenAI (GPT/Codex) | API key | Varies by model |
| DeepSeek | API key / local | V3 ~$0.27/$1.10 per 1M tok |
| Google Gemini | API key | Large context |
| Grok (xAI) | API key | 4.1 mini ~$0.20/$0.50 per 1M tok |
| **Ollama (local)** | `OLLAMA_API_KEY` | **$0** — auto-detected at `127.0.0.1:11434` |

```bash
openclaw models set deepseek/deepseek-chat      # cloud
openclaw models set ollama/deepseek-r1:14b       # local
```

> Full pricing table, config, and routing strategy: [categories/model-providers.md](categories/model-providers.md).

---

## OpenClaw Skills

**Skills** are modular capabilities stored as directories with a `SKILL.md` metadata file. They can be bundled, installed globally, or stored per-workspace (workspace skills take precedence). Every skill on **ClawHub** is also an **MCP server**.

- **[ClawHub](https://clawhub.ai)** — Official registry. **13,700+ skills** *(source: ClawHub, late Feb 2026)*; vector-embedding search, version history, community reviews, and post-ClawHavoc VirusTotal scan badges.
- **[clawskills.sh](https://clawskills.sh)** — Curated skill discovery.
- **[VoltAgent/awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills)** — **5,400+** filtered & categorized skills from the official registry.

### Top-ranked skills (community-tested, 2026)

| Skill | Category | What it does |
|---|---|---|
| **GOG (Google Workspace)** | Productivity | Gmail, Calendar, Drive, Docs, Sheets, Contacts via one integration. Consistently the most-downloaded productivity skill. |
| **Browser / Web automation** | Automation | Browse sites, extract data, fill forms, screenshot — the most-used skill of 2026. |
| **Exa Search** | Research | High-quality semantic web search for research workflows. |
| **Notion** | Knowledge | Read/write Notion as a knowledge base. |
| **knowledge-base** | Knowledge | Drop URLs/PDFs/tweets/YouTube into chat for auto-ingestion + semantic search. |
| **Self-Improving Agent** | Meta | Automatic cost & speed optimization of your workflows. |
| **Database / NL-SQL** | Databases | Natural-language queries → SQL → readable results. |
| **Email assistant** | Email | Draft, categorize, extract action items, handle routine mail. |
| **Calendar** | Calendar | Schedule, remind, resolve conflicts across Google/Outlook. |

> Recommended starter set: **Google Workspace + Notion + Exa Search + Self-Improving Agent** — covers the highest-frequency time-sinks.
>
> ⚠️ **Install safely** — see [Security](#openclaw-security) before adding skills. Browse full categories in [skills/README.md](skills/README.md).

---

## OpenClaw MCP Servers

OpenClaw speaks the **Model Context Protocol (MCP)**. MCP servers are portable and also work with Claude Desktop, Cursor, VS Code and any MCP-compatible host. ClawHub hosts **3,200+ MCP skills** across dozens of categories *(source: ClawHub, Feb 2026)*.

| Resource | Description | Link |
|---|---|---|
| **MCP guide (official)** | How OpenClaw uses MCP via the CLI. | [docs.openclaw.ai/cli/mcp](https://docs.openclaw.ai/cli/mcp) |
| **mcporter** | Install & manage MCP servers for OpenClaw. | [mcporter.sh](https://mcporter.sh) |
| **McPorter guide** | Walkthrough for MCP install/management. | [openclawlaunch.com](https://openclawlaunch.com/guides/openclaw-mcporter) |
| **ClawHub MCP listings** | 3,200+ MCP servers, categorized. | [clawhub.ai](https://clawhub.ai) |

**Categories:** Database · Search · Browser · Cloud · Filesystem · Financial · Productivity. Deep dive: [mcp/README.md](mcp/README.md).

---

## OpenClaw Deployments

Your config and memory travel with you across deployment types — start on a Pi, move to a VPS later.

| Strategy | Notes | Reference |
|---|---|---|
| **Local (macOS/Linux)** | `npm`/`pnpm`/`bun` global install + launchd/systemd daemon. | [docs](https://docs.openclaw.ai) |
| **Docker** | Recommended for servers/cloud. `docker-setup.sh` + Compose v2, ≥2 GB RAM. | [docs/install/docker](https://docs.openclaw.ai/install/docker) |
| **Raspberry Pi** | Most popular 24/7 self-host: low power, silent. Pi OS Lite 64-bit. | [community guides](https://openclawn.com/self-hosting-openclaw-installation-guide/) |
| **VPS / dedicated** | Harden network exposure (`DOCKER-USER` firewall). | [hostinger guide](https://www.hostinger.com/tutorials/how-to-set-up-openclaw) |
| **NixOS** | `nix-openclaw` + `clawdinators` modules. | [nix-openclaw](https://github.com/openclaw/nix-openclaw) |
| **Ansible** | Hardened, repeatable deployments. | [openclaw-ansible](https://github.com/openclaw/openclaw-ansible) |
| **.NET runtime** | Self-hosted gateway + runtime in .NET (NativeAOT-friendly), community. | [clawdotnet/openclaw.net](https://github.com/clawdotnet/openclaw.net) |

Curated guides & comparison: [deployments/README.md](deployments/README.md).

---

## OpenClaw Hardware

| Hardware | Best for | Notes |
|---|---|---|
| **Raspberry Pi** | Always-on home agent | Most popular self-host target. |
| **Mac mini / Mac Studio** | Voice + local models | Native Talk Mode; strong local inference. |
| **Linux mini PC** | Low-power 24/7 | Good price/perf for headless gateways. |
| **VPS / cloud server** | Remote, scalable | Pair with hardening + dashboards. |
| **ESP / embedded node** | IoT presence | Via `esp-openclaw-node`. |

---

## OpenClaw Integrations (Channels)

OpenClaw answers you on the channels you already use. Officially supported:

`WhatsApp` · `Telegram` · `Slack` · `Discord` · `Google Chat` · `Signal` · `iMessage` · `IRC` · `Microsoft Teams` · `Matrix` · `Feishu` · `LINE` · `Mattermost` · `Nextcloud Talk` · `Nostr` · `Synology Chat` · `Tlon` · `Twitch` · `Zalo` · `WeChat` · `QQ` · `WebChat`

Setup notes per channel: [integrations/README.md](integrations/README.md).

---

## OpenClaw Knowledge & Memory Systems

OpenClaw ships a **RAG-lite local memory**: SQLite-backed, chunks your Markdown knowledge, generates embeddings, stores a local `.sqlite` index.

| Resource | Description | Link |
|---|---|---|
| **knowledge-base skill** | Auto-ingest URLs/PDFs/tweets/YouTube + semantic search. | [ClawHub](https://clawhub.ai) |
| **Local-first RAG with SQLite** | Using SQLite for agent memory. | [PingCAP](https://www.pingcap.com/blog/local-first-rag-using-sqlite-ai-agent-memory-openclaw/) |
| **RAG pipeline guide (2026)** | Full RAG build on OpenClaw. | [Stormap](https://stormap.ai/post/building-a-rag-pipeline-with-openclaw) |
| **Postgres memory** | Scaling memory beyond local SQLite. | [write-up](https://medium.com/@C.Dalrymple/customising-my-openclaw-instance-with-rag-retrieval-augmented-generation-0a4fc933c639) |

> ⚠️ Skills can write to `MEMORY.md` / `SOUL.md` — these are persistence vectors abused during ClawHavoc. Audit them. See [Security](#openclaw-security).
>
> 📊 Ingestion/retrieval diagrams + scaling options: [categories/memory.md](categories/memory.md).

---

## OpenClaw Security

> 🛑 **OpenClaw is an AI with hands** — it reads/writes your files and runs shell commands. Treat security as non-negotiable.

### Official docs

- **[Security (Gateway)](https://docs.openclaw.ai/gateway/security)** — sandbox modes, scopes, allow/deny lists, channel access.
- **[Secrets management](https://docs.openclaw.ai/gateway/secrets)** — `${VAR_NAME}` references; never hardcode keys.

### Key concepts

- **Sandbox modes:** `off` (trusted internal only) → `basic` (restricted shell, limited env) → `strict` (filesystem-restricted, no network, minimal syscalls).
- **Scope:** `agent` vs `tree` — controls whether sub-agents inherit the sandbox.
- **Least privilege:** per-agent tool allow/deny lists + channel access controls.
- **Audit:** `openclaw security audit --fix` after every config change or skill install.

### Known incidents (learn from them)

- **ClawHavoc (Jan 2026):** hundreds of malicious ClawHub skills (Atomic Stealer payloads, keyloggers, malicious writes to `MEMORY.md`/`SOUL.md`). Outcome: VirusTotal badges added to the registry. **Always vet a skill before install.**
- **Plaintext-credential design risk:** API keys historically stored in one plaintext file readable by every skill — isolate secrets and limit skill scope.

### Hardening guides

| Guide | Source |
|---|---|
| Five-step securing guide | [Auth0](https://auth0.com/blog/five-step-guide-securing-moltbot-ai-agent/) |
| Architecture & hardening | [Nebius](https://nebius.com/blog/posts/openclaw-security) |
| Security & sandboxing concepts | [Stanza](https://www.stanza.dev/concepts/openclaw-security-sandboxing) |
| Security audit checklist | [SafePasswordGenerator](https://safepasswordgenerator.net/blog/openclaw-security-audit-checklist/) |
| Why sandboxing is non-negotiable | [VibeAudits](https://vibeaudits.com/blog/securing-your-openclaw-instance-why-sandboxing-is-non-negotiable) |

Full playbook: [security/README.md](security/README.md).

---

## Dashboards & Monitoring

All community-built (none are officially endorsed). Watch sessions, costs, memory, and health.

| Tool | Description | Link |
|---|---|---|
| **OpenClaw Dashboard** (tugcantopaloglu) | Secure real-time dashboard: auth, TOTP MFA, cost tracking, live feed, memory browser. | [repo](https://github.com/tugcantopaloglu/openclaw-dashboard) |
| **openclaw-dashboard** (mudrii) | Zero-dependency command center; per-model cost breakdown, sessions, cron, token usage. | [repo](https://github.com/mudrii/openclaw-dashboard) |
| **Mission Control** | Most popular dashboard; Kanban board over WebSocket for live task dispatch. | [guide](https://www.bitdoze.com/best-openclaw-dashboards/) |
| **Control UI** | Built-in gateway dashboard (`packages/ui`). | [docs](https://docs.openclaw.ai) |

Comparison + others (LobsterBoard, Clawtrol, AI Maestro…): [categories/dashboards.md](categories/dashboards.md).

---

## OpenClaw Workflows

Real-world automations. Each entry in the library includes a diagram, setup, required skills/MCP, estimated cost and complexity.

| Workflow | Description |
|---|---|
| **Inbox Management** | Triage, draft, and label email autonomously. |
| **Executive Assistant** | Calendar, reminders, briefings across channels. |
| **Research Assistant** | Search → fetch → synthesize → save to knowledge base. |
| **Meeting Assistant** | Notes ingestion (Granola), action-item extraction. |
| **CRM / Lead Gen** | Enrich contacts, log interactions, follow-ups. |
| **Knowledge Management** | Auto-ingest links/PDFs, semantic recall. |
| **Travel Automation** | Itineraries, bookings, place lookups (goplaces). |

Full library with diagrams & cost estimates: [workflows/README.md](workflows/README.md) · use-case collection: [hesamsheikh/awesome-openclaw-usecases](https://github.com/hesamsheikh/awesome-openclaw-usecases).

---

## OpenClaw Business Use Cases

Customer Support · Sales · Recruiting · Operations · Marketing · Internal Knowledge. Patterns, ROI notes, and required skills: [categories/business.md](categories/business.md).

---

## Developer Ecosystem

- **SDK** — `packages/sdk` for custom tools & plugins ([docs](https://docs.openclaw.ai)).
- **Tachikoma** — unified model interface SDK ([tachikoma.build](https://tachikoma.build)).
- **mcporter / acpx** — MCP & Agent Client Protocol tooling.
- **plugin-inspector / crabpot / kitchen-sink** — plugin testing & fixtures.
- **cookbook** — templates & example apps ([repo](https://github.com/openclaw/cookbook)).
- **clawbench** — benchmarking suite ([repo](https://github.com/openclaw/clawbench)) · see [benchmarks/](benchmarks/).

---

## OpenClaw Research

| Resource | Description | Link |
|---|---|---|
| **OpenClaw — Wikipedia** | Encyclopedic overview, history, incidents. | [link](https://en.wikipedia.org/wiki/OpenClaw) |
| **Architecture, Explained** | System-architecture deep dive. | [ppaolo](https://ppaolo.substack.com/p/openclaw-system-architecture-overview) |
| **Deep Dive: Architecture, Code & Ecosystem** | Long-form technical analysis. | [Medium](https://medium.com/@dingzhanjun/deep-dive-into-openclaw-architecture-code-ecosystem-e6180f34bd07) |
| **OpenClaw, OpenAI and the future** | Creator's essay. | [steipete.me](https://steipete.me/posts/2026/openclaw) |
| **What is OpenClaw?** | Vendor-neutral primer. | [DigitalOcean](https://www.digitalocean.com/resources/articles/what-is-openclaw) |

More papers, benchmarks & security research: [research/README.md](research/README.md).

---

## Learning Resources

| Resource | Type | Link |
|---|---|---|
| **Official docs** | Reference | [docs.openclaw.ai](https://docs.openclaw.ai) |
| **OpenClaw Full Tutorial for Beginners** | Article | [freeCodeCamp](https://www.freecodecamp.org/news/openclaw-full-tutorial-for-beginners/) |
| **OpenClaw Full Course: Setup, Skills, Voice, Memory** | Video | [YouTube](https://www.youtube.com/watch?v=vte-fDoZczE) |
| **Ultimate Beginner's Guide to OpenClaw** | Video | [YouTube](https://www.youtube.com/watch?v=st534T7-mdE) |
| **Running OpenClaw in Docker** | TIL | [Simon Willison](https://til.simonwillison.net/llms/openclaw-docker) |

---

## Other Awesome Lists

Credit where due — other community-maintained lists worth browsing:

| List | Focus |
|---|---|
| [VoltAgent/awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills) | 5,400+ categorized skills |
| [vincentkoc/awesome-openclaw](https://github.com/vincentkoc/awesome-openclaw) | Skills, plugins, memory, MCP, deploy stacks |
| [alvinreal/awesome-openclaw](https://github.com/alvinreal/awesome-openclaw) | Official projects, skills, dashboards, guides |
| [rohitg00/awesome-openclaw](https://github.com/rohitg00/awesome-openclaw) | General ecosystem |
| [LHL3341/awesome-claws](https://github.com/LHL3341/awesome-claws) | Products, skills, communities (EN/中文) |
| [LAMBDASOFT-org/awesome-openclaw-ecosystem](https://github.com/LAMBDASOFT-org/awesome-openclaw-ecosystem) | Platforms & infrastructure |
| [hesamsheikh/awesome-openclaw-usecases](https://github.com/hesamsheikh/awesome-openclaw-usecases) | Real-world use cases |
| [thewh1teagle/awesome-openclaw](https://thewh1teagle.github.io/awesome-openclaw/) | Curated site |

---

## OpenClaw Quality Score

We score notable projects **0–100** across six weighted dimensions. Methodology and the live scorecard live in [benchmarks/quality-score.md](benchmarks/quality-score.md).

| Dimension | Weight |
|---|---|
| Maintenance (recent commits/releases) | 25 |
| Documentation | 20 |
| Community (stars, contributors, activity) | 15 |
| Reliability (tests, CI, issue resolution) | 15 |
| Security (sandboxing, audits, no incidents) | 15 |
| Ease of installation | 10 |

> Scores are recomputed by the [weekly automation](.github/workflows/maintenance.yml). We publish the formula so anyone can reproduce a score — no opaque rankings.

---

## Contributing

PRs are warmly welcome — see **[CONTRIBUTING.md](CONTRIBUTING.md)** for the entry format, required metadata, and quality bar. Every resource must be **real, reachable, and relevant**. By contributing you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).

## Maintenance

This list is maintained with weekly [GitHub Actions](.github/workflows/maintenance.yml) that check links, flag inactive projects, and refresh stats. Statistics are dated and sourced at the point of writing; the ecosystem moves fast, so always confirm live numbers at the source.

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)

To the extent possible under law, contributors have waived all copyright and related or neighboring rights to this work. See [LICENSE](LICENSE) (CC0 1.0).

<div align="center">

**Built for the OpenClaw community. The lobster way. 🦞**

</div>
