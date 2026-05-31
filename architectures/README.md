# OpenClaw Ecosystem Maps & Architecture Diagrams

[← Back to main list](../README.md)

Reference diagrams for understanding and deploying OpenClaw. All diagrams render on GitHub via Mermaid.

## 1. Ecosystem landscape

```mermaid
graph TD
    Core["OpenClaw Core<br/>gateway · runtime · canvas · cli · sdk · ui"]
    Skills["Skills & MCP<br/>ClawHub registry"]
    Crawlers["Local-first crawlers<br/>discrawl · slacrawl · wacrawl · telecrawl …"]
    Infra["Infra & SDKs<br/>mcporter · acpx · Tachikoma · clawpatch"]
    Native["Native tools<br/>Peekaboo · imsg · wacli · gogcli …"]
    Deploy["Deployment<br/>Docker · Nix · Ansible · Pi · VPS"]

    Core --> Skills
    Core --> Crawlers
    Core --> Infra
    Core --> Native
    Core --> Deploy
```

## 2. Runtime / request flow

```mermaid
sequenceDiagram
    participant U as User (channel)
    participant G as Gateway
    participant R as Agent Runtime
    participant L as Model (Claude/GPT/…)
    participant T as Tools
    U->>G: message
    G->>R: routed event
    R->>R: assemble context + memory
    R->>L: prompt
    L-->>R: tool call(s)
    R->>T: execute (browser/exec/fetch…)
    T-->>R: results
    R->>L: continue
    L-->>R: final answer
    R-->>G: reply
    G-->>U: message
```

## 3. Security architecture

```mermaid
graph TD
    Req["Incoming request"] --> CA["Channel access control"]
    CA --> PAIR["Pairing / DM security"]
    PAIR --> ALLOW["Per-agent tool allow/deny"]
    ALLOW --> SB{"Sandbox mode"}
    SB -- off --> X["Trusted internal only"]
    SB -- basic --> Y["Restricted shell + limited env"]
    SB -- strict --> Z["FS-restricted · no network · minimal syscalls"]
    Y --> SEC["Secrets via \${VAR_NAME}"]
    Z --> SEC
```

## 4. Deployment topology (Pi → VPS portability)

```mermaid
graph LR
    subgraph Portable["Portable state"]
      CFG["~/.openclaw (config·memory·keys)"]
      WS["~/openclaw/workspace"]
    end
    Pi["Raspberry Pi (24/7)"] -. move .-> VPS["VPS / Docker"]
    CFG --- Pi
    CFG --- VPS
    WS --- Pi
    WS --- VPS
```

## 5. Business automation reference

```mermaid
graph TD
    CH["Customer channels"] --> AGW["OpenClaw Gateway"]
    AGW --> RT["Runtime + skills"]
    RT --> CRM["CRM / Database MCP"]
    RT --> KB["Knowledge base (RAG)"]
    RT --> NOTE["Notifications / email"]
    RT --> DASH["Dashboard (cost·sessions·audit)"]
```

> Contribute more diagrams (Skills Landscape, MCP Landscape) via [PR](../CONTRIBUTING.md).
