# OpenClaw Knowledge & Memory (RAG)

[← Back to main list](../README.md)

OpenClaw ships a **RAG-lite local memory**: it chunks your Markdown knowledge, generates embeddings, and stores the index in a local SQLite `.sqlite` file — no external vector DB required.

> **Sources:** [Local-First RAG with SQLite (PingCAP)](https://www.pingcap.com/blog/local-first-rag-using-sqlite-ai-agent-memory-openclaw/), [Building a RAG Pipeline (Stormap)](https://stormap.ai/post/building-a-rag-pipeline-with-openclaw), [knowledge-base skill](https://clawhub.ai).

## Ingestion pipeline

```mermaid
flowchart LR
    SRC["Sources<br/>Markdown · URLs · PDFs · tweets · YouTube"] --> ING["knowledge-base skill<br/>(drop in chat to ingest)"]
    ING --> CHUNK["Chunk into passages"]
    CHUNK --> EMB["Generate embeddings"]
    EMB --> DB[("Local SQLite index (.sqlite)")]
```

## Retrieval at query time

```mermaid
sequenceDiagram
    participant U as User
    participant R as Runtime
    participant DB as SQLite index
    participant L as Model
    U->>R: question
    R->>DB: semantic search (embedding similarity)
    DB-->>R: top-k passages
    R->>L: prompt + retrieved context
    L-->>R: grounded answer
    R-->>U: reply (with sources)
```

## Memory layers

```mermaid
graph TD
    A["Persona / always-on<br/>MEMORY.md · SOUL.md"] --> P["Injected every turn"]
    B["Knowledge base<br/>SQLite RAG index"] --> Q["Retrieved on demand"]
    C["Session transcript<br/><sessionId>.jsonl"] --> S["Conversation history"]
```

| Layer | What it is | Lifetime |
|---|---|---|
| Persona files | `MEMORY.md`, `SOUL.md`, `IDENTITY.md` | Always injected |
| Knowledge base | SQLite embedding index over your docs | Retrieved per query |
| Session | Append-only JSONL transcript | Per conversation |

## Scaling beyond local

| Resource | When | Link |
|---|---|---|
| SQLite (default) | Personal / single host | [PingCAP write-up](https://www.pingcap.com/blog/local-first-rag-using-sqlite-ai-agent-memory-openclaw/) |
| Postgres + pgvector | Team / larger corpora | [community guide](https://medium.com/@C.Dalrymple/customising-my-openclaw-instance-with-rag-retrieval-augmented-generation-0a4fc933c639) |
| Full RAG pipeline | Custom chunking/rerank | [Stormap guide](https://stormap.ai/post/building-a-rag-pipeline-with-openclaw) |

> ⚠️ **Security:** skills can write to `MEMORY.md` / `SOUL.md`, which are injected every turn — a known persistence vector abused during ClawHavoc. Review what your skills write. See [Security](../security/README.md).
