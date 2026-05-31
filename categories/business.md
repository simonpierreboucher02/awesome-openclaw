# OpenClaw Business Use Cases

[← Back to main list](../README.md)

How teams put a local-first agent to work. Each pattern lists the skills/MCP that make it real. Pair every deployment with the [Security](../security/README.md) checklist and a [dashboard](dashboards.md) for cost control.

| Use case | What the agent does | Skills / MCP |
|---|---|---|
| **Customer Support** | Triage tickets, draft replies, pull answers from the knowledge base, escalate. | knowledge-base, Email assistant, Database MCP |
| **Sales** | Enrich leads, log activity, schedule follow-ups, prep call briefs. | CRM (clawdex), Exa Search, Calendar |
| **Recruiting** | Source candidates, summarize resumes, schedule interviews. | Browser, Calendar, Email assistant |
| **Operations** | Automate routine ops, monitor systems, run scheduled reports. | cron, Database MCP, Browser |
| **Marketing** | Draft content, track competitors, post to social channels. | Browser, Twitch/Discord actions, Notion |
| **Internal Knowledge** | Ingest docs/wikis, answer staff questions, keep a living KB. | knowledge-base, Notion, RAG memory |

## Reference: customer support automation

```mermaid
flowchart TD
    T["Inbound ticket / message"] --> CL["Classify + prioritize"]
    CL --> KB["Search knowledge base (RAG)"]
    KB --> CONF{"Confident answer?"}
    CONF -- yes --> DR["Draft reply"]
    DR --> APP{"Auto-send policy?"}
    APP -- yes --> SEND["Send + log to CRM"]
    APP -- no --> REV["Queue for human review"]
    CONF -- no --> ESC["Escalate to human"]
    ESC --> LOG["Log to CRM / Database MCP"]
    SEND --> LOG
```

## Adoption signals

- Chinese firms **Tencent** and **Z.ai** announced OpenClaw-based services (2026).
- Community adaptations target **DeepSeek** and **WeChat**.
- Note the regulatory context: in March 2026 the Chinese government restricted state agencies from using OpenClaw — relevant for compliance-sensitive deployments.

## ROI notes

Cost is **token-dominated**. To keep it predictable:

```mermaid
flowchart LR
    V["Task volume"] --> R{"Stakes?"}
    R -- "high-volume / low-stakes" --> L["Local model (Ollama, \$0)"]
    R -- "everyday" --> M["Mid-tier (Sonnet / GPT)"]
    R -- "high-stakes" --> F["Flagship (Opus)"]
    L --> D["Dashboard tracks per-model spend"]
    M --> D
    F --> D
```

- Route cheaper models for routine tasks; reserve flagship models for hard reasoning ([model routing](model-providers.md)).
- Install the **Self-Improving Agent** skill to auto-optimize cost/speed.
- Monitor per-model spend with a [dashboard](dashboards.md).
- Use local models for high-volume, low-stakes tasks.
