# Sequence Diagrams

Interaction flows for kilo-synthesis core operations.

## Document Ingestion

How a document enters the knowledge graph -- from raw file to typed ontology nodes with provenance.

```mermaid
sequenceDiagram
    actor User
    participant CLI as kilo CLI
    participant Cognee as Cognee Pipeline
    participant LLM as LLM Server<br/>(llama.cpp)
    participant Embed as Embedding Server
    participant PG as PostgreSQL
    participant Promo as Promotion Pipeline
    participant Onto as Ontology Tables

    User->>CLI: kilo ingest document.pdf
    CLI->>CLI: Validate file, detect MIME type
    CLI->>Cognee: Submit document for processing

    rect rgb(40, 40, 60)
        Note over Cognee,Embed: Cognee processing pipeline
        Cognee->>Cognee: Chunk document (semantic boundaries)
        Cognee->>LLM: Extract entities & relationships
        LLM-->>Cognee: Structured entity graph
        Cognee->>Embed: Generate embeddings for chunks
        Embed-->>Cognee: Vector embeddings (dims=768)
    end

    Cognee->>PG: Store in cognee graph_nodes table
    Note over PG: Raw Cognee output:<br/>untyped nodes, edges, embeddings

    rect rgb(50, 40, 40)
        Note over Promo,Onto: Ontology promotion (kilo-specific)
        PG->>Promo: Read raw graph_nodes
        Promo->>Promo: Classify entities against ontology types<br/>(Person, Concept, Event, Place, ...)
        Promo->>Promo: Assign confidence scores
        Promo->>Promo: Build provenance chain<br/>(source_doc, extraction_method, timestamp)
        Promo->>Onto: INSERT typed nodes
        Promo->>Onto: INSERT edges with relationship types
        Promo->>Onto: INSERT provenance records
    end

    Note over Onto: Bitemporal columns set:<br/>valid_from = document date<br/>tx_from = NOW()

    Onto-->>CLI: Ingestion summary (nodes, edges, types)
    CLI-->>User: Ingested 14 entities, 23 relationships<br/>from document.pdf
```

## Knowledge Query

Semantic search across the knowledge graph, returning confidence-weighted results with full provenance.

```mermaid
sequenceDiagram
    actor User
    participant CLI as kilo CLI
    participant Embed as Embedding Server
    participant PG as PostgreSQL<br/>(pgvector + HNSW)
    participant Rank as Result Ranker
    participant Prov as Provenance Engine

    User->>CLI: kilo query "What do I know about distributed systems?"
    CLI->>Embed: Encode query string
    Embed-->>CLI: Query vector (dims=768)

    CLI->>PG: Semantic search via pgvector HNSW index
    Note over PG: SELECT *, embedding <=> query_vec AS distance<br/>FROM ontology_nodes<br/>ORDER BY distance<br/>LIMIT 50

    PG-->>CLI: Candidate nodes (ranked by vector distance)

    CLI->>Rank: Score candidates
    Note over Rank: Factors:<br/>- Vector similarity<br/>- Confidence score<br/>- Source count<br/>- Recency weight<br/>- Node type relevance

    Rank-->>CLI: Ranked results with composite scores

    loop For each top-K result
        CLI->>Prov: Get provenance chain
        Prov->>PG: Query provenance records + edges
        PG-->>Prov: Source documents, extraction methods,<br/>corroboration count
        Prov-->>CLI: Provenance summary
    end

    CLI-->>User: Rich display: results table<br/>with confidence, sources, provenance
```

## Temporal Query

Bitemporal querying -- what did the system know, and when did it know it.

```mermaid
sequenceDiagram
    actor User
    participant CLI as kilo CLI
    participant PG as PostgreSQL
    participant Hist as History Engine<br/>(get_node_history)
    participant Recon as State Reconstructor

    User->>CLI: kilo query --when "March 2024"<br/>"What did I know about Kubernetes?"

    CLI->>CLI: Parse temporal constraint<br/>valid_from <= 2024-03-31<br/>valid_to >= 2024-03-01

    CLI->>PG: Bitemporal range query
    Note over PG: WHERE valid_from <= '2024-03-31'<br/>AND (valid_to IS NULL<br/>  OR valid_to >= '2024-03-01')<br/>AND tx_from <= NOW()<br/>AND (tx_to IS NULL<br/>  OR tx_to >= NOW())

    PG-->>CLI: Nodes valid in March 2024

    CLI->>Hist: Traverse version chains

    loop For each matching node
        Hist->>PG: get_node_history(node_id)
        PG-->>Hist: Version chain<br/>(v1: created Jan, v2: updated Mar, v3: revised Jun)
        Hist->>Hist: Select version active at March 2024
    end

    Hist-->>Recon: Temporally-filtered node versions

    Recon->>Recon: Reconstruct knowledge state<br/>as of March 2024
    Recon->>Recon: Annotate with temporal context<br/>("learned from X, later revised in June")

    Recon-->>CLI: Point-in-time knowledge snapshot

    CLI-->>User: Knowledge state as of March 2024<br/>with revision annotations
```

## Service Startup

Orchestrated startup of local services -- each dependency verified before proceeding.

```mermaid
sequenceDiagram
    actor User
    participant CLI as kilo CLI
    participant PG as PostgreSQL
    participant Redis as Redis
    participant LLM as LLM Server<br/>(llama.cpp)
    participant Embed as Embedding Server

    User->>CLI: kilo up

    rect rgb(40, 50, 40)
        Note over CLI,PG: Database startup
        CLI->>PG: pg_ctl start
        loop Health poll (max 30s)
            CLI->>PG: pg_isready
            PG-->>CLI: accepting connections
        end
        CLI->>PG: Run pending migrations
        PG-->>CLI: Schema up to date
    end

    rect rgb(40, 40, 50)
        Note over CLI,Redis: Cache startup
        CLI->>Redis: redis-server --daemonize yes
        loop Health poll
            CLI->>Redis: PING
            Redis-->>CLI: PONG
        end
    end

    rect rgb(50, 40, 50)
        Note over CLI,LLM: LLM server startup
        CLI->>LLM: subprocess.Popen(llama-server, ...)
        CLI->>CLI: Non-blocking log monitor<br/>via select() on stdout/stderr
        loop Health poll + log streaming
            CLI->>LLM: GET /health
            LLM-->>CLI: {"status": "loading model"}
            CLI-->>User: LLM: loading model...
        end
        LLM-->>CLI: {"status": "ok"}
        Note over LLM: Idle timeout: 60s<br/>(auto-shutdown when unused)
    end

    rect rgb(50, 50, 40)
        Note over CLI,Embed: Embedding server startup
        CLI->>Embed: Start embedding service
        loop Health poll
            CLI->>Embed: GET /health
            Embed-->>CLI: {"status": "ok"}
        end
    end

    CLI->>CLI: All services verified

    CLI-->>User: All services running<br/>PostgreSQL :5432<br/>Redis :6379<br/>LLM :8080<br/>Embeddings :8081
```
