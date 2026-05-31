# OpenClaw Model Providers

[← Back to main list](../README.md)

OpenClaw is **model-agnostic**. In 2026 the LLM layer became a **provider plugin system** — register multiple providers and **swap at runtime without rebuilding**. You can even run different models for different tasks in one instance.

> **Sources:** [Model providers (docs)](https://docs.openclaw.ai/concepts/model-providers), [Provider directory](https://docs.openclaw.ai/providers), [Ollama (docs)](https://docs.openclaw.ai/providers/ollama), [MindStudio — runtime-swappable providers](https://www.mindstudio.ai/blog/openclaw-april-2026-model-agnostic-provider-manifest), [haimaker — supported models](https://haimaker.ai/blog/openclaw-supported-models-list/). Prices below are vendor list prices captured in 2026 and **will drift** — always confirm at the provider.

## Provider registry

```mermaid
graph TD
    RT["Agent Runtime"] --> REG["Provider registry (plugins)"]
    REG --> AN["Anthropic — Claude"]
    REG --> OA["OpenAI — GPT / Codex"]
    REG --> DS["DeepSeek"]
    REG --> GM["Google Gemini"]
    REG --> GR["Grok (xAI)"]
    REG --> OL["Ollama — local"]
    classDef local fill:#e6ffe6,stroke:#2e7d32;
    class OL local;
```

## Supported providers

| Provider | Auth | Notes |
|---|---|---|
| **Anthropic (Claude)** | API token *or* Claude CLI reuse | Strong tool-use & reasoning. |
| **OpenAI (GPT / Codex)** | API key | First-class; OpenAI-compatible HTTP endpoints exposed by the Gateway too. |
| **DeepSeek** | API key *or* local | Very low cost; popular for budget setups. |
| **Google Gemini** | API key | Large context options. |
| **Grok (xAI)** | API key | Cheap "mini" tiers. |
| **Ollama (local)** | `OLLAMA_API_KEY` opt-in | Auto-detected at `http://127.0.0.1:11434`; **$0** cost. |

## Indicative pricing (per 1M tokens, 2026 list prices)

> ⚠️ Prices change frequently — treat as **relative**, not current. Verify before budgeting.

| Model | Input | Output |
|---|---:|---:|
| Claude Opus 4.5 | $15 | $75 |
| Claude Sonnet 4.6 | $3 | $15 |
| DeepSeek V3 | ~$0.27 | ~$1.10 |
| Grok 4.1 mini | $0.20 | $0.50 |
| Ollama (any local model) | $0 | $0 |

## Configuration examples

**Cloud (DeepSeek):**
```bash
export DEEPSEEK_API_KEY=sk-...
openclaw models set deepseek/deepseek-chat
```

**Local (DeepSeek via Ollama):**
```bash
ollama pull deepseek-r1:14b
openclaw models set ollama/deepseek-r1:14b
```

## Routing strategy (tiered models)

Use cheap/fast models for routine turns and a flagship for hard reasoning.

```mermaid
flowchart TD
    T["Incoming task"] --> C{"Complexity / stakes?"}
    C -- "routine / high-volume" --> CHEAP["Local (Ollama) or DeepSeek/Grok mini"]
    C -- "daily assistant" --> MID["Claude Sonnet / GPT mid-tier"]
    C -- "high-stakes reasoning" --> TOP["Claude Opus / GPT flagship"]
    CHEAP --> OUT["Response"]
    MID --> OUT
    TOP --> OUT
```

**Common pattern:** Sonnet-class for everyday assistant work, Opus-class for high-stakes operations, local models for bulk/low-stakes tasks. Install the **Self-Improving Agent** skill to auto-optimize cost vs. speed.

## Cost-control checklist

- [ ] Set a default cheap model; escalate per task.
- [ ] Use local Ollama for high-volume, low-stakes work ($0 tokens).
- [ ] Monitor per-model spend with a [dashboard](dashboards.md).
- [ ] Cap context/memory injection (selective skill injection already helps).
