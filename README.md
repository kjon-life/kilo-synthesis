# kilo-synthesis

[![Python 3.12+](https://img.shields.io/badge/python-3.12+-blue.svg)](https://www.python.org/downloads/)
[![PostgreSQL 18](https://img.shields.io/badge/postgresql-18-336791.svg)](https://www.postgresql.org/)
[![License: All Rights Reserved](https://img.shields.io/badge/license-All%20Rights%20Reserved-red.svg)](LICENSE)
[![Status: Alpha](https://img.shields.io/badge/status-alpha-orange.svg)]()

**The gap between how we store information and how we actually know things is a provenance problem.**

Every fact you've learned has metadata you're silently discarding: when you learned it, how confident you were, what source it came from, whether it's still true. Your notes app doesn't track any of this. Neither does your "second brain." They store text and pretend it's knowledge.

kilo-synthesis is a local-first knowledge graph that treats personal knowledge the way an auditor treats a ledger -- every entry is sourced, timestamped, and queryable. Two independent time axes. Typed ontology over generic graph. Confidence scoring per fact. The entire system runs on a laptop because that's where your knowledge lives and that's where it should stay.

---

## Why This Exists

Knowledge management tools have followed the same arc as every other information system: filing cabinets to digital documents to wikis to Notion and Obsidian. Each generation added surface area -- formatting, linking, search -- but none changed the underlying data model. A note in Obsidian is structurally identical to a note on a legal pad. It's a string with a timestamp.

Obsidian's graph view looks like a knowledge graph but it's a link map over flat files. Notion's databases look structured but they're spreadsheets with better CSS. None of these tools can answer: *"What did I believe about X six months ago, and what changed my mind?"* None of them distinguish between something you read once and something you've verified through three independent sources.

Once you have enough information that its *reliability* matters -- not just its retrievability -- you need the metadata. Version control solved this for code. Append-only logs solved it for financial systems. kilo-synthesis applies the same structural logic to personal knowledge.

See [docs/vision.md](docs/vision.md) for the expanded thesis.

---

## Architecture

The system runs entirely on a MacBook Pro M2 with 16GB RAM. No cloud dependency. No API keys required for core functionality.

For detailed diagrams, see [docs/architecture.md](docs/architecture.md).

### Bi-Temporal Modeling

Two independent time axes on every fact:

- **Valid time** -- when the fact was true in the world
- **Transaction time** -- when the system recorded it

A custom `version_ontology_node()` PostgreSQL function chains versions. You can query "what did the system know at time T" independently from "what was true at time T." History is never destroyed, only versioned. If you've worked with append-only data structures or content-addressed storage, the motivation is immediately familiar.

### Typed Ontology

Not a property graph with string labels. A typed ontology with enforced schemas:

- **5 base classes**: Identity, Knowledge, Artifact, Event, Temporal
- **13+ entity types**: Person, Concept, Document, Skill, Goal, Organization...
- **6 edge classes**: Structural, Semantic, Causal, Temporal, Personal, Epistemic
- **30+ relationship types** with defined semantics

This is the difference between a filesystem and a database. Generic graphs give you flexibility at the cost of queryability. Typed ontology gives you both -- every node has a schema, every relationship has semantics, and the query layer knows what questions are well-formed.

### Provenance Tracking

Every fact records:

| Field | Description |
|---|---|
| `source_type` | `user_input`, `document_ingestion`, `conversation`, `inference`, `web_scrape`, `external_api` |
| `source_ref` | URI to origin material |
| `confidence` | `0.0` to `1.0`, updated on corroboration |

A fact ingested from a PDF and a fact you typed manually have different trust profiles. A fact corroborated by three sources carries different confidence than one from a single conversation. The system knows the difference.

### Cognee Bridge

[Cognee](https://github.com/topoteretes/cognee) handles document ingestion and entity extraction -- turning unstructured text into triples. Cognee's output is generic. kilo-synthesis promotes extracted entities into the typed ontology and maintains a bidirectional link via `source_ref`. Generic extraction in, typed knowledge out. The bridge is where unstructured meets structured without losing the receipt.

### Security Model

Multi-tenancy via PostgreSQL Row-Level Security. Not application-level authorization bolted on top -- row-level policy enforcement at the database engine. Every query is scoped by tenant automatically. The security boundary is the storage layer, not the app layer.

### Hardware-Aware Tuning

HNSW vector indexes (pgvector 0.8.1) tuned for actual hardware: `m=16`, `ef_construction=64`, optimized for SSD latency rather than assuming datacenter NVMe. LLM inference via llama.cpp with idle-timeout monitoring and non-blocking log parsing. The system manages its own memory pressure on constrained hardware.

---

## Tech Stack

| Component | Technology |
|---|---|
| Database | PostgreSQL 18 + pgvector |
| Cache | Redis 7 |
| LLM (local) | llama.cpp -- Qwen3-4B + Nomic-embed-text-v1.5 |
| Language | Python 3.12 |
| CLI | Typer + Rich |
| Package manager | uv |
| Ingestion | Cognee |

---

## Current State

**Alpha.** ~1,700 lines of Python. 9 architecture decision records. The ontology is defined, the bi-temporal model works, the Cognee bridge is functional, the CLI exists.

This is not production-hardened. It's the architecture proving itself.

**What works:**
- Bi-temporal knowledge graph with version chaining
- Typed ontology with enforced node/edge schemas
- Provenance tracking and confidence scoring
- Document ingestion via Cognee bridge
- CLI for graph queries and knowledge entry
- Row-level security for multi-tenancy
- Hardware-tuned vector search

**What doesn't exist yet:**
- Web UI
- Collaborative editing
- Cloud deployment
- Comprehensive test coverage
- API surface beyond CLI

**Scale path:** MacBook Pro M2 --> NVIDIA DGX Spark --> Railway (cloud).

---

## Quick Start

```bash
# Prerequisites: PostgreSQL 18, Redis 7, Python 3.12+, uv

# Clone and install
git clone https://github.com/kjon-life/kilo-synthesis.git
cd kilo-synthesis
uv sync

# Database setup
createdb kilo_synthesis
uv run alembic upgrade head

# Start services
uv run kilo start

# Add your first knowledge entry
uv run kilo add "The speed of light is 299,792,458 m/s" \
  --source-type user_input \
  --confidence 0.99
```

See [docs/setup.md](docs/setup.md) for detailed installation and configuration.

---

## Project Structure

```
kilo-synthesis/
├── src/kilo_synthesis/       # Core application
│   ├── models/               # Ontology and graph models
│   ├── temporal/             # Bi-temporal engine
│   ├── ingestion/            # Cognee bridge and pipelines
│   ├── security/             # RLS and tenant isolation
│   └── cli/                  # Typer CLI interface
├── docs/                     # Architecture, ADRs, guides
│   ├── architecture.md       # System diagrams
│   ├── vision.md             # Expanded thesis
│   ├── ontology.md           # Type system reference
│   └── adr/                  # Architecture decision records
├── tests/
├── pyproject.toml
└── README.md
```

---

## Documentation

| Document | Description |
|---|---|
| [Architecture](docs/architecture.md) | System diagrams and component interaction |
| [Vision](docs/vision.md) | Extended thesis and design philosophy |
| [Ontology](docs/ontology.md) | Type system, base classes, edge semantics |
| [ADRs](docs/adr/) | Architecture decision records |
| [Contributing](CONTRIBUTING.md) | Development workflow and standards |
| [Setup](docs/setup.md) | Installation and configuration guide |

---

## Contributing

This project is in early alpha. Contributions are welcome -- see [CONTRIBUTING.md](CONTRIBUTING.md) for development workflow, coding standards, and how to submit changes.

---

## License

[All Rights Reserved](LICENSE) -- Copyright (c) 2025 Jon H. Williams.
