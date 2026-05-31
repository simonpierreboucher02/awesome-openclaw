# OpenClaw Ecosystem Maps & Architecture Diagrams

[← Back to main list](../README.md)

The visual reference for understanding, deploying, and securing OpenClaw. Every diagram is authored inline with [Mermaid](https://mermaid.js.org/) so it renders on GitHub and stays diffable.

> **Sources:** [official docs](https://docs.openclaw.ai), [Architecture Explained (ppaolo)](https://ppaolo.substack.com/p/openclaw-system-architecture-overview), [Gateway deep dive (Stanza)](https://www.stanza.dev/courses/openclaw/gateway-fundamentals/openclaw-gateway-architecture-deep-dive), [DeepWiki](https://deepwiki.com/openclaw/openclaw/15.1-architecture-deep-dive). Ports/paths reflect documented defaults (Feb 2026) and are configurable.

## Contents

- [1. Ecosystem landscape](#1-ecosystem-landscape)
- [2. Hub-and-spoke topology](#2-hub-and-spoke-topology)
- [3. Process & port map](#3-process--port-map)
- [4. Execution pipeline (the AI loop)](#4-execution-pipeline-the-ai-loop)
- [5. Request lifecycle (sequence)](#5-request-lifecycle-sequence)
- [6. System-prompt assembly](#6-system-prompt-assembly)
- [7. Session state & storage](#7-session-state--storage)
- [8. Provider plugin system](#8-provider-plugin-system)
- [9. Multi-agent routing](#9-multi-agent-routing)
- [10. Sub-agents](#10-sub-agents)
- [11. Cron / scheduled jobs](#11-cron--scheduled-jobs)
- [12. Canvas & A2UI](#12-canvas--a2ui)
- [13. Nodes & companion apps](#13-nodes--companion-apps)
- [14. Skill resolution & precedence](#14-skill-resolution--precedence)
- [15. Security architecture](#15-security-architecture)
- [16. Deployment topology](#16-deployment-topology)
- [17. Business automation reference](#17-business-automation-reference)

---

## 1. Ecosystem landscape

```mermaid
graph TD
    Core["OpenClaw Core<br/>gateway · runtime · canvas · cli · sdk · ui"]
    Skills["Skills & MCP<br/>ClawHub registry"]
    Crawlers["Local-first crawlers<br/>discrawl · slacrawl · wacrawl · telecrawl …"]
    Infra["Infra & SDKs<br/>mcporter · acpx · Tachikoma · clawpatch"]
    Native["Native tools<br/>Peekaboo · imsg · wacli · gogcli …"]
    Deploy["Deployment<br/>Docker · Nix · Ansible · Pi · VPS"]
    Dash["Dashboards<br/>Mission Control · cost · sessions"]

    Core --> Skills
    Core --> Crawlers
    Core --> Infra
    Core --> Native
    Core --> Deploy
    Core --> Dash
```

---

## 2. Hub-and-spoke topology

OpenClaw follows a **hub-and-spoke** design: a single always-on **Gateway** is the control plane between every input surface and the AI agent.

```mermaid
graph LR
    subgraph Surfaces["Input surfaces (spokes)"]
      WA[WhatsApp]
      TG[Telegram]
      DC[Discord]
      SL[Slack]
      IM[iMessage]
      MAC[macOS app]
      WEB[Web UI / WebChat]
      CLI[CLI]
    end
    GW(("Gateway<br/>control plane"))
    RT["Agent Runtime"]
    WA --- GW
    TG --- GW
    DC --- GW
    SL --- GW
    IM --- GW
    MAC --- GW
    WEB --- GW
    CLI --- GW
    GW --> RT
```

---

## 3. Process & port map

The Gateway is one process exposing a single port for WebSocket control/RPC, HTTP APIs (including **OpenAI-compatible** endpoints), and the Control UI. **Canvas** runs as a *separate* process for crash + security isolation.

```mermaid
graph TD
    subgraph GWProc["Gateway process — port 18789 (default)"]
      WS["WebSocket control / RPC"]
      HTTP["HTTP APIs<br/>(OpenAI-compatible endpoints)"]
      UI["Control UI"]
      CRON["Cron scheduler<br/>(runs in-process)"]
    end
    subgraph CVProc["Canvas process — port 18793 (default)"]
      A2UI["A2UI renderer<br/>(agent-writable content)"]
    end
    GWProc -. push updates .-> CVProc
```

> ⚠️ **Cron runs inside the Gateway process** — if the Gateway isn't running continuously, scheduled jobs do not fire. Canvas isolation means a Canvas crash leaves the Gateway running.

---

## 4. Execution pipeline (the AI loop)

The Agent Runtime runs the loop end-to-end: assemble context → call model → execute tools (validated by a policy chain) → feed results back → stream the answer → persist the transcript.

```mermaid
flowchart TD
    A["Channel adapter receives message"] --> B["Gateway routes to (or creates) session"]
    B --> C["Assemble system prompt<br/>IDENTITY.md · SOUL.md · TOOLS.md<br/>+ relevant skills + memory files"]
    C --> D["Call Pi Agent<br/>context + tool registry"]
    D --> E["Model streams response"]
    E --> F{"Tool call?"}
    F -- yes --> G["Policy chain validation<br/>(sandbox · allow/deny · scope)"]
    G --> H["Execute tool<br/>browser · exec · fetch · canvas · cron …"]
    H --> I["Feed tool result back to model"]
    I --> E
    F -- no --> J["Stream final response to channel"]
    J --> K["Write transcript to session JSONL"]
```

---

## 5. Request lifecycle (sequence)

```mermaid
sequenceDiagram
    participant U as User (channel)
    participant CA as Channel adapter
    participant G as Gateway
    participant R as Agent Runtime
    participant P as Policy chain
    participant L as Model provider
    participant T as Tools
    U->>CA: message (webhook)
    CA->>CA: normalize to internal format
    CA->>G: routed event
    G->>G: DM/group? @mention? permissions?
    G->>R: dispatch to session
    R->>R: assemble context + memory
    R->>L: prompt (+ tool registry)
    L-->>R: stream + tool call(s)
    R->>P: validate tool call
    P-->>R: allow / deny
    R->>T: execute (if allowed)
    T-->>R: results
    R->>L: continue
    L-->>R: final answer
    R-->>G: reply
    G-->>CA: outbound
    CA-->>U: message
    R->>R: append to <sessionId>.jsonl
```

---

## 6. System-prompt assembly

Each turn, the runtime builds the prompt from identity/persona files, **only the skills relevant to the turn** (discovery ≠ blanket injection), and memory.

```mermaid
graph LR
    ID["IDENTITY.md"] --> SP["System prompt"]
    SOUL["SOUL.md (persona)"] --> SP
    TOOLS["TOOLS.md"] --> SP
    SK["Relevant skills only<br/>(selective injection)"] --> SP
    MEM["Memory files<br/>(MEMORY.md + RAG index)"] --> SP
    SP --> MODEL["→ Model"]
```

> Selective injection keeps prompts small: the runtime *discovers* all skills but injects only those relevant to the current turn, protecting latency, cost, and model performance.

---

## 7. Session state & storage

All session state is owned by the Gateway; UI clients query it. Transcripts are append-only JSONL and are auto-repaired if malformed.

```mermaid
graph TD
    GW["Gateway (owns all session state)"] --> IDX["~/.openclaw/agents/&lt;agentId&gt;/sessions/sessions.json"]
    GW --> T1["…/sessions/&lt;sessionId&gt;.jsonl"]
    GW --> T2["…/sessions/&lt;sessionId&gt;.jsonl"]
    UIC["UI clients / dashboards"] -. query .-> GW
```

| Path | Holds |
|---|---|
| `~/.openclaw/agents/<agentId>/sessions/sessions.json` | Session index |
| `~/.openclaw/agents/<agentId>/sessions/<sessionId>.jsonl` | Append-only transcript |
| `~/.openclaw/` | Config, memory, API keys |
| `~/openclaw/workspace` | Files the agent can access |

---

## 8. Provider plugin system

In 2026 the LLM layer moved from hard-coded to a **provider plugin system** — register Anthropic, OpenAI, DeepSeek, Gemini, Ollama, Grok and others, and **swap at runtime without rebuilding**.

```mermaid
graph TD
    RT["Agent Runtime"] --> REG["Provider registry"]
    REG --> AN["Anthropic (Claude)"]
    REG --> OA["OpenAI (GPT/Codex)"]
    REG --> DS["DeepSeek"]
    REG --> GM["Google Gemini"]
    REG --> GR["Grok"]
    REG --> OL["Ollama (local, 127.0.0.1:11434)"]
    classDef local fill:#e6ffe6,stroke:#2e7d32;
    class OL local;
```

See [model-providers.md](../categories/model-providers.md) for the pricing table and routing strategy.

---

## 9. Multi-agent routing

Route inbound channels/accounts/peers to **isolated agents** — each with its own workspace and per-agent sessions.

```mermaid
graph TD
    IN["Inbound (channel · account · peer)"] --> RTR{"Routing rules"}
    RTR -->|work Slack| A1["Agent: Work<br/>workspace A · skills A"]
    RTR -->|personal WhatsApp| A2["Agent: Personal<br/>workspace B · skills B"]
    RTR -->|family group| A3["Agent: Home<br/>workspace C · skills C"]
```

---

## 10. Sub-agents

A sub-agent runs in its own session, does focused work, and **returns a summary** — keeping the main chat responsive.

```mermaid
sequenceDiagram
    participant Main as Main agent
    participant Sub as Sub-agent (own session)
    Main->>Sub: delegate task (e.g. "research X")
    activate Sub
    Sub->>Sub: tools + model loop
    Sub-->>Main: summary only
    deactivate Sub
    Main-->>Main: continue main thread
```

---

## 11. Cron / scheduled jobs

```mermaid
flowchart LR
    DEF["Define cron job<br/>(cron tool)"] --> SCH["Gateway scheduler"]
    SCH --> TICK{"Time reached &<br/>Gateway running?"}
    TICK -- no --> SKIP["Job does NOT run"]
    TICK -- yes --> BG["Isolated background task"]
    BG --> RES["Result / notification"]
```

> Because cron lives **inside** the Gateway, a stopped Gateway = missed jobs. Run the Gateway as a daemon (launchd/systemd) or container for reliable scheduling.

---

## 12. Canvas & A2UI

The agent writes HTML with embedded A2UI attributes; the Canvas server parses it and pushes interactive UI to browser clients over WebSocket.

```mermaid
sequenceDiagram
    participant Ag as Agent
    participant CV as Canvas server (18793)
    participant BR as Browser client
    Ag->>CV: canvas update (HTML + A2UI attrs)
    CV->>CV: parse A2UI attributes
    CV-->>BR: push content over WebSocket
    BR->>BR: render interactive interface
    BR-->>CV: user interaction events
    CV-->>Ag: events
```

> Canvas serves **agent-writable** content, so it is a distinct security boundary — kept off the main Gateway port on purpose.

---

## 13. Nodes & companion apps

Companion apps (macOS menu-bar; iOS/Android) pair as **nodes**. After pairing, the Gateway advertises node-scoped capability URLs (for Canvas/A2UI) bound to the node's WS session that **expire quickly**.

```mermaid
graph TD
    MB["macOS menu-bar app"] -. pair .-> GW["Gateway"]
    IOS["iOS node"] -. pair .-> GW
    AND["Android node"] -. pair .-> GW
    GW --> CAP["Node-scoped capability URLs<br/>(bound to WS session · short-lived)"]
    CAP --> CV["Canvas / A2UI access"]
```

---

## 14. Skill resolution & precedence

When a skill name resolves, OpenClaw searches roots **in order** and the first match wins — workspace beats managed beats bundled.

```mermaid
flowchart TD
    S["Resolve skill /name"] --> W1["&lt;workspace&gt;/skills"]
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

More in [skills/README.md](../skills/README.md).

---

## 15. Security architecture

```mermaid
graph TD
    Req["Incoming request"] --> CA["Channel access control"]
    CA --> PAIR["Pairing / DM security"]
    PAIR --> ALLOW["Per-agent tool allow/deny"]
    ALLOW --> SB{"Sandbox mode"}
    SB -- off --> X["Trusted internal only"]
    SB -- basic --> Y["Restricted shell + limited env"]
    SB -- strict --> Z["FS-restricted · no network · minimal syscalls"]
    Y --> SCOPE{"Scope"}
    Z --> SCOPE
    SCOPE -- agent --> S1["This agent only"]
    SCOPE -- tree --> S2["Sub-agents inherit"]
    S1 --> SEC["Secrets via \${VAR_NAME}"]
    S2 --> SEC
```

Threat model + ClawHavoc attack chain: [security/README.md](../security/README.md).

---

## 16. Deployment topology

```mermaid
graph LR
    subgraph Portable["Portable state (travels with you)"]
      CFG["~/.openclaw (config·memory·keys)"]
      WS["~/openclaw/workspace"]
    end
    Pi["Raspberry Pi (24/7)"] -. migrate .-> VPS["VPS / Docker"]
    CFG --- Pi
    CFG --- VPS
    WS --- Pi
    WS --- VPS
```

Decision tree + Docker topology: [deployments/README.md](../deployments/README.md).

---

## 17. Business automation reference

```mermaid
graph TD
    CH["Customer channels"] --> AGW["OpenClaw Gateway"]
    AGW --> RT["Runtime + skills"]
    RT --> CRM["CRM / Database MCP"]
    RT --> KB["Knowledge base (RAG)"]
    RT --> NOTE["Notifications / email"]
    RT --> DASH["Dashboard (cost·sessions·audit)"]
    RT --> ESC{"Escalate?"}
    ESC -- yes --> HUMAN["Human handoff"]
    ESC -- no --> AUTO["Autonomous resolution"]
```

> Contribute more diagrams (Skills Landscape, MCP Landscape, voice pipeline) via [PR](../CONTRIBUTING.md).
