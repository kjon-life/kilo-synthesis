# Architecture

> Local-first knowledge synthesis on Apple Silicon.
> Every component runs on your machine. No API keys. No cloud dependencies. Full sovereignty over your knowledge graph.

---

## System Architecture

The stack is deliberately vertical: a single CLI process orchestrates storage, inference, and knowledge extraction. No container runtime, no orchestrator, no service mesh. Just processes managed by `kilo start` and supervised with health checks.

<!-- Mermaid source: assets/mermaid/architecture.mmd -->
![System Architecture](assets/images/architecture.png)

**Why these choices:**

- **PostgreSQL 18 + pgvector** -- one database for relational data, graph triples, *and* vector similarity search. HNSW indexing (`m=16, ef_construction=64`) gives sub-millisecond approximate nearest neighbor lookups without a separate vector store.
- **Redis 7** -- hot cache for repeated queries and session state. Data persists to SSD but can be fully rebuilt from PostgreSQL.
- **llama.cpp** -- Metal-accelerated inference with no Python overhead. Two server instances: one for generation (Qwen3-4B), one for embeddings (nomic-embed). The optional proxy on :8082 rewrites model names so Cognee and other OpenAI-compatible clients can target the local servers transparently.
- **Cognee** -- handles the hard work of document chunking, entity extraction, and triple generation. Feeds raw triples into the promotion pipeline.
- **Typed Ontology** -- generic triples get promoted to typed nodes and edges with provenance tracking. This is what makes the knowledge graph queryable and trustworthy.

---

## Service Startup Flow

`kilo start` boots services sequentially. Each service must pass a health check before the next one starts. This avoids race conditions and gives clear error messages when something fails.

<!-- Mermaid source: assets/mermaid/service-startup.mmd -->
![Service Startup Flow](assets/images/service-startup.png)

**Key design decisions in startup:**

- **Sequential boot with idempotent checks** -- each service check is "already running?" before attempting a start. Running `kilo start` twice is safe.
- **Non-blocking log monitoring** -- `select()` on the llama-server subprocess stdout/stderr means we can watch for startup messages without blocking the main thread. No threads, no asyncio for this path.
- **60-second idle timeout** -- llama.cpp model loading on Metal takes 5-15 seconds for the 4B model. 60 seconds gives plenty of margin for cold starts while failing fast on actual errors.
- **External SSD paths** -- PostgreSQL and Redis data live on fast external storage (`/Volumes/postgres_hot/`, `/Volumes/redis_hot/`), keeping the system drive clean and making backups trivial (clone the volume).

---

## Data Flow: Ingestion to Queryable Knowledge

Documents enter the system raw and exit as typed, provenance-tracked ontology nodes and vector embeddings. The pipeline has three stages: extraction, promotion, and indexing.

<!-- Mermaid source: assets/mermaid/dataflow.mmd -->
![Data Flow: Ingestion to Queryable Knowledge](assets/images/dataflow.png)

**Three stages, one database:**

1. **Extraction** -- Cognee chunks the document, sends chunks to the local LLM for entity and relation extraction. Output: generic `(subject, predicate, object)` triples with no type constraints.
2. **Promotion** -- generic triples get promoted to typed ontology nodes and edges. Type resolution maps free-text entities to ontology classes. Validation checks cardinality and domain/range constraints. Every promoted triple gets a provenance stamp: source document, extraction timestamp, confidence score.
3. **Indexing** -- typed nodes and edge labels get embedded via nomic-embed and stored in pgvector with HNSW indexing. This enables both structured graph traversal (`kilo query`) and semantic similarity search (`kilo ask`). Both paths converge for RAG-style synthesis.

---

## Memory Budget

The system is designed for a 16 GB Apple Silicon machine. Every byte is accounted for.

<!-- Mermaid source: assets/mermaid/memory-budget.mmd -->
![Memory Budget](assets/images/memory-budget.png)

| Component | Allocation | Notes |
|---|---|---|
| **Qwen3-4B-Q4_K_M** | 2.5 GB | Q4_K_M quantization. Metal GPU offload. |
| **nomic-embed-text-v1.5** | 0.5 GB | 137M params, F16. Runs on Metal. |
| **PostgreSQL 18** | 2.0 GB | `shared_buffers = 2GB`, `work_mem = 64MB` |
| **Redis 7** | 1.0 GB | `maxmemory 1gb`, LRU eviction policy |
| **Cognee + Python** | 2.0 GB | Includes transformer tokenizers, graph libs |
| **macOS + System** | 4.0 GB | Kernel, WindowServer, Spotlight, etc. |
| **Headroom** | 4.0 GB | For spikes during ingestion, query batches |

4 GB of headroom is deliberate. During heavy ingestion the LLM and embedding servers both run at peak while PostgreSQL handles concurrent writes. The headroom prevents swap pressure, which on Apple Silicon causes immediate, noticeable latency spikes.

---

## Scale Path

The architecture is designed to run on a MacBook today and scale to dedicated hardware or cloud without rewriting application code. The boundary between "local" and "remote" is the service port.

<!-- Mermaid source: assets/mermaid/scale-path.mmd -->
![Scale Path](assets/images/scale-path.png)

**What changes at each stage:**

| | MacBook Pro M2 | DGX Spark | Railway (Cloud) |
|---|---|---|---|
| **Memory** | 16 GB unified | 128 GB unified | Per-container limits |
| **Models** | Qwen3-4B (Q4) | Qwen3-72B (FP16) | API or self-hosted |
| **Users** | Single | Multi-user | Multi-tenant |
| **Storage** | External SSD | NVMe array | Managed Postgres |
| **Change needed** | -- | Model config, memory limits | Add Dockerfiles, env vars |

The key insight: because every service communicates over `localhost:{port}`, the CLI and knowledge layer don't care whether inference runs on a MacBook GPU, a DGX Spark's Grace Blackwell chip, or a Railway container. Swap the model path and memory config; everything else stays the same.

---

## Port Map

Quick reference for all network services:

| Port | Service | Protocol | Notes |
|---|---|---|---|
| **5432** | PostgreSQL 18 | TCP | pgvector, HNSW indexes |
| **6379** | Redis 7 | TCP | Cache, session state |
| **8080** | llama-server (LLM) | HTTP | OpenAI-compatible `/v1/chat/completions` |
| **8081** | llama-server (Embed) | HTTP | OpenAI-compatible `/v1/embeddings` |
| **8082** | LLM Proxy (optional) | HTTP | Model name rewriting for client compat |

All services bind to `127.0.0.1` only. Nothing is exposed to the network by default.
