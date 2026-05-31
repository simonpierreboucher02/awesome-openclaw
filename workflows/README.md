# OpenClaw Workflow Library

[← Back to main list](../README.md)

Reusable, real-world automations. Each workflow lists the **skills** and **MCP servers** it needs, a rough **cost/complexity** rating, and a diagram. Costs are dominated by model-token usage and vary by provider/model — treat ratings as relative.

> Community use-case collection: [hesamsheikh/awesome-openclaw-usecases](https://github.com/hesamsheikh/awesome-openclaw-usecases)

| Complexity | Meaning |
|---|---|
| 🟢 Low | One channel, 1–2 skills, no sub-agents. |
| 🟡 Medium | Multiple skills, scheduled (cron), some memory. |
| 🔴 High | Sub-agents, multiple integrations, RAG, dashboards. |

---

## 1. Inbox Management 🟢→🟡
Triage, label, draft, and (optionally) send email.

- **Skills:** GOG / Google Workspace, Email assistant
- **MCP:** Productivity MCP
- **Cost:** Low–Medium · **Complexity:** 🟡

```mermaid
flowchart LR
  M[New email] --> A[Agent classifies]
  A --> L[Label + prioritize]
  A --> D[Draft reply]
  D --> H{Auto-send?}
  H -- yes --> S[Send]
  H -- no --> R[Queue for review]
```

## 2. Executive Assistant 🟡
Calendar, reminders, and daily briefings across your channels.

- **Skills:** Calendar, GOG, knowledge-base
- **MCP:** Productivity MCP
- **Cost:** Medium · **Complexity:** 🟡

## 3. Research Assistant 🟡→🔴
Search → fetch → synthesize → store.

- **Skills:** Exa Search, web_fetch, knowledge-base, Notion
- **MCP:** Search MCP
- **Cost:** Medium · **Complexity:** 🔴

```mermaid
flowchart LR
  Q[Question] --> SR[Exa search]
  SR --> F[Fetch sources]
  F --> SY[Synthesize]
  SY --> KB[(Knowledge base)]
  SY --> OUT[Answer in chat]
```

## 4. Meeting Assistant 🟡
Ingest notes, extract action items, follow up.

- **Skills:** graincrawl (Granola), Calendar, Email assistant
- **Cost:** Medium · **Complexity:** 🟡

## 5. CRM / Lead Generation 🔴
Enrich contacts, log interactions, schedule follow-ups.

- **Skills:** CRM/contacts (clawdex), Email assistant, Browser
- **MCP:** Database MCP
- **Cost:** Medium–High · **Complexity:** 🔴

## 6. Knowledge Management 🟡
Drop URLs/PDFs/tweets/YouTube into chat → auto-ingest + semantic recall.

- **Skills:** knowledge-base, Notion
- **Memory:** local SQLite RAG
- **Cost:** Low–Medium · **Complexity:** 🟡

## 7. Travel Automation 🟡
Itineraries, place lookups, bookings.

- **Skills:** goplaces, Browser, Calendar
- **Cost:** Medium · **Complexity:** 🟡

```mermaid
flowchart LR
    REQ["Trip request"] --> PL["goplaces lookups"]
    PL --> OPT["Compare options (Browser)"]
    OPT --> ITIN["Build itinerary"]
    ITIN --> CAL["Add to Calendar"]
    CAL --> NOTIFY["Confirm in chat"]
```

---

## Orchestration pattern: a fan-out research desk 🔴

For heavy tasks, the main agent delegates to **sub-agents** (each in its own session) and synthesizes their summaries — keeping your chat responsive.

```mermaid
flowchart TD
    M["Main agent"] --> S1["Sub-agent: search web"]
    M --> S2["Sub-agent: read internal KB"]
    M --> S3["Sub-agent: check calendar/email"]
    S1 --> SUM["Summaries"]
    S2 --> SUM
    S3 --> SUM
    SUM --> M
    M --> ANS["Synthesized answer + saved to KB"]
```

---

## Workflow template

When contributing a workflow, use this structure:

```markdown
### Name 🟢/🟡/🔴
One-line description.
- **Skills:** …
- **MCP servers:** …
- **Channels:** …
- **Estimated cost:** Low/Medium/High (token-dominated)
- **Complexity:** 🟢/🟡/🔴
- **Diagram:** mermaid flowchart
- **Setup:** numbered steps
```
