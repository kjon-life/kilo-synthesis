# Roadmap

Project phases, milestones, and honest status of what's built vs. planned.

## Visual Timeline

```mermaid
gantt
    title kilo-synthesis Development Roadmap
    dateFormat YYYY-MM-DD
    axisFormat %b %Y

    section Phase 0: Foundation
    Service orchestration (PG, Redis, llama.cpp)  :done, p0_svc, 2024-12-01, 2025-01-15
    CLI framework (Typer + Rich)                  :done, p0_cli, 2024-12-15, 2025-01-20
    Ontology schema design                        :done, p0_ont, 2025-01-01, 2025-02-01
    Architecture decision records                 :done, p0_adr, 2025-01-10, 2025-02-05

    section Phase 1: Core Pipeline
    Apply ontology migration                      :active, p1_mig, 2025-02-01, 2025-02-15
    Initialize Self node                          :active, p1_self, 2025-02-05, 2025-02-20
    Cognee to Ontology promotion pipeline          :p1_promo, 2025-02-10, 2025-03-15
    Document ingestion workflow                   :p1_ingest, 2025-02-20, 2025-03-30

    section Phase 2: Query Layer
    Semantic search API                           :p2_search, 2025-03-15, 2025-04-15
    Graph traversal queries                       :p2_graph, 2025-04-01, 2025-04-30
    Temporal query support                        :p2_temporal, 2025-04-15, 2025-05-15
    Confidence-weighted retrieval                 :p2_conf, 2025-05-01, 2025-05-30

    section Phase 3: Intelligence
    DSPy + GEPA prompt optimization               :p3_dspy, 2025-05-15, 2025-06-30
    Automated knowledge corroboration             :p3_corrob, 2025-06-01, 2025-07-15
    Cross-source confidence reconciliation        :p3_recon, 2025-06-15, 2025-07-30
    Learning from query patterns                  :p3_learn, 2025-07-01, 2025-08-15

    section Phase 4: Scale
    DGX Spark deployment option                   :p4_dgx, 2025-08-01, 2025-09-15
    Railway cloud deployment                      :p4_rail, 2025-08-15, 2025-09-30
    Multi-user collaboration                      :p4_multi, 2025-09-01, 2025-10-30
    API layer for external tools                  :p4_api, 2025-09-15, 2025-11-15
```

## Phase Details

### Phase 0 -- Foundation (Complete)

What we built and why.

| Deliverable | Status | Notes |
|---|---|---|
| Service orchestration | Done | PostgreSQL, Redis, llama.cpp managed as local services with health polling |
| CLI framework | Done | Typer for commands, Rich for display, structured as `kilo <verb>` |
| Ontology schema design | Done | Bitemporal tables, typed nodes/edges, provenance tracking |
| Architecture decision records | Done | ADR format documenting key technical choices |

**Key decisions made:**
- Local-first architecture (no cloud dependency for core operation)
- Bitemporal data model (valid time + transaction time)
- Cognee as the ingestion backbone with a typed promotion layer on top
- llama.cpp for LLM inference (runs on consumer hardware, no API costs)

### Phase 1 -- Core Pipeline (Current)

The critical path: getting documents into the knowledge graph with proper typing and provenance.

| Deliverable | Status | Notes |
|---|---|---|
| Apply ontology migration | In Progress | SQL migration from schema design to live PostgreSQL |
| Initialize Self node | In Progress | Bootstrap the graph with the owner as the root entity |
| Cognee to Ontology promotion | Planned | Map raw Cognee graph_nodes to typed ontology tables |
| Document ingestion workflow | Planned | End-to-end: file in, knowledge graph updated |

**What "done" looks like:**
`kilo ingest paper.pdf` produces typed nodes (Person, Concept, Event), edges with relationship types, embeddings indexed via pgvector HNSW, and provenance records tying every fact back to its source.

### Phase 2 -- Query Layer (Next)

Making the knowledge graph useful -- ask questions, get answers with evidence.

| Deliverable | Status | Notes |
|---|---|---|
| Semantic search API | Planned | pgvector HNSW index, query embedding, cosine similarity |
| Graph traversal queries | Planned | Follow edges to discover connected knowledge |
| Temporal query support | Planned | "What did I know about X in March 2024?" |
| Confidence-weighted retrieval | Planned | Rank results by source count, corroboration, recency |

**Target interaction:**
```
$ kilo query "distributed consensus algorithms"
  1. Raft Protocol          [0.94] 3 sources, learned 2024-03
  2. Paxos                  [0.87] 2 sources, learned 2024-01
  3. Byzantine Fault Tol.   [0.72] 1 source,  learned 2024-06
```

### Phase 3 -- Intelligence (Future)

Moving from retrieval to reasoning -- the system learns how to learn.

| Deliverable | Status | Notes |
|---|---|---|
| DSPy + GEPA optimization | Planned | Tune prompts against the user's actual knowledge patterns |
| Automated corroboration | Planned | Cross-reference claims across sources automatically |
| Confidence reconciliation | Planned | When sources disagree, surface the conflict explicitly |
| Query pattern learning | Planned | Adapt retrieval based on how the user actually queries |

### Phase 4 -- Scale (Horizon)

From personal tool to deployable platform.

| Deliverable | Status | Notes |
|---|---|---|
| DGX Spark deployment | Planned | Option for users with NVIDIA DGX Spark hardware |
| Railway cloud deployment | Planned | One-click cloud deployment for non-local use |
| Multi-user collaboration | Planned | Shared knowledge graphs with per-user provenance |
| External API layer | Planned | REST/GraphQL API for tool integrations |

## Principles Governing This Roadmap

1. **Each phase must be usable on its own.** Phase 1 produces a working ingestion tool. Phase 2 produces a working query tool. No phase is just "infrastructure for the next phase."

2. **Local-first, cloud-optional.** Every phase works on a single machine. Cloud deployment in Phase 4 is an option, not a requirement.

3. **Provenance is non-negotiable.** Every phase that touches data must maintain the provenance chain. If we can't trace a fact back to its source, we don't store it.

4. **Dates are estimates, scope is commitments.** The Gantt chart shows rough timing. What matters is the scope of each phase -- the dates will shift as we learn.
