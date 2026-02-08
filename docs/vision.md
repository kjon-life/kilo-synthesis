# Vision

## The Problem Is Structural

Personal knowledge management is stuck in the same place source code was before version control. We have sophisticated editors and even linking systems, but the underlying data model is flat text with timestamps. That's a document, not knowledge.

Consider what happened to code. Before `diff` and `patch`, programmers managed versions by copying files and appending dates to filenames. The tooling was adequate right up until it wasn't -- until projects grew complex enough that knowing *what changed, when, and why* became more important than having the latest copy. Version control didn't just make collaboration possible. It changed the fundamental data model from "a file" to "a history of changes with attribution."

The same structural pressure exists for personal knowledge. We accumulate facts, beliefs, references, and insights across dozens of sources -- conversations, documents, articles, experience. None of our tools model the metadata that determines whether those facts are reliable: where they came from, when they were true, how many sources corroborate them, whether they've been superseded. We store the conclusion and discard the reasoning chain. Then we wonder why our notes feel stale six months later.

---

## Three Properties Knowledge Systems Need

### 1. Temporal Validity

Facts are not eternally true. "The CEO of OpenAI is Sam Altman" had a different truth value on November 18, 2023 than it did on November 16, 2023. "My understanding of Rust's borrow checker" changes over months. A knowledge system that can't represent time-bounded truth is modeling a static snapshot and calling it knowledge.

Bi-temporal modeling addresses this with two independent time axes: *valid time* (when the fact was true in the world) and *transaction time* (when the system recorded it). This distinction matters more than it appears. It lets you ask "what did I know at time T?" separately from "what was true at time T?" -- a question that has obvious audit applications but is equally critical for understanding how your own thinking has evolved.

Financial systems solved this decades ago. Append-only ledgers, bitemporal databases in banking and insurance, regulatory audit trails -- the pattern is well-established. Personal knowledge just hasn't been treated as something that warrants the same rigor.

### 2. Provenance and Confidence

Not all information is created equal. A fact you read in a peer-reviewed paper, a fact someone mentioned in passing, and a fact you inferred from two other facts have fundamentally different reliability profiles. Current tools treat them identically: they're all text in a note.

Provenance tracking records the source type, source reference, and a confidence score for every fact. Confidence isn't static -- it updates when additional sources corroborate or contradict. This is structurally identical to the problem crypto auditors face when evaluating data integrity: you need to know where information came from, how much you trust the channel, and whether the content has changed since you first recorded it.

The practical implication: you can ask your knowledge graph "show me everything I believe about X with confidence below 0.5" and get a list of facts that deserve re-verification. No notebook gives you that.

### 3. Typed Structure

Obsidian and Roam gave us bidirectional links, which are better than no links. But a link between two notes tells you nothing about the *nature* of the relationship. "Einstein" linked to "general relativity" could mean he invented it, he taught it, he contradicted it, or he was mentioned in the same document. The link exists. The semantics don't.

A typed ontology replaces string-labeled connections with a schema: defined entity types (Person, Concept, Document, Skill, Goal), defined edge classes (Structural, Semantic, Causal, Temporal, Personal, Epistemic), and defined relationship types within each class. The query layer knows what questions are well-formed because the schema constrains what relationships can exist between what types.

This is the difference between a filesystem and a database. You lose the ability to throw anything anywhere. You gain the ability to ask structured questions and get reliable answers.

---

## Local-First as a Design Constraint

This is not a feature. It's a constraint that shapes every architectural decision.

Your knowledge is the most personal data you have. It's a map of how you think, what you've read, what you believe, where you're uncertain. Sending that to a cloud service as a prerequisite for basic functionality is a design choice that prioritizes the vendor's economics over the user's sovereignty.

kilo-synthesis runs entirely on a MacBook Pro M2 with 16GB RAM. PostgreSQL, Redis, and llama.cpp all run locally. No API keys required for core functionality. Cloud is a scaling option for when the dataset outgrows laptop hardware or when you want multi-device sync. It is never a dependency.

The HNSW vector indexes are tuned for actual laptop SSD latency, not datacenter NVMe assumptions. The LLM inference runs with idle-timeout monitoring to manage memory pressure on constrained hardware. These are implementation details that only matter if you treat "runs on a laptop" as a hard requirement rather than a demo mode.

---

## The Cognee Bridge: Unstructured In, Typed Out

The hardest problem isn't storing structured knowledge. It's getting knowledge *into* structured form from the messy, multi-format sources where it actually lives: PDFs, conversations, web pages, manual notes.

[Cognee](https://github.com/topoteretes/cognee) handles document ingestion and entity extraction -- it's effective at turning unstructured text into triples. But Cognee's output is generic: untyped entities and relationships without schema enforcement.

The kilo-synthesis bridge promotes extracted entities into the typed ontology. A generic "person" triple becomes a typed `Person` node with defined attributes. A generic "related_to" edge becomes a specific `AUTHORED` or `STUDIED` or `CONTRADICTS` relationship. The bridge maintains a bidirectional link via `source_ref` so you can always trace a typed fact back to the unstructured source it was extracted from.

This is the same problem Supplyco faces in manufacturing intelligence: heterogeneous, multi-format, multi-source data that needs to become something a system can reason about. Different domain, identical structural challenge.

---

## What Exists vs. What's Planned

### Built and Working (Alpha)

- Bi-temporal knowledge graph with `version_ontology_node()` version chaining
- Typed ontology: 5 base classes, 13+ entity types, 6 edge classes, 30+ relationship types
- Provenance tracking with source type, source reference, confidence scoring
- Cognee bridge for document ingestion with typed entity promotion
- PostgreSQL Row-Level Security for multi-tenant isolation
- CLI via Typer + Rich for graph queries and knowledge entry
- Hardware-tuned HNSW vector indexes (pgvector 0.8.1)
- Local LLM inference via llama.cpp (Qwen3-4B + Nomic-embed-text-v1.5)

~1,700 lines of Python. 9 architecture decision records. The architecture is proving itself. It is not production-hardened.

### Planned

- **Confidence model refinement** -- the current heuristic (source type + corroboration count) needs a more rigorous trust framework. Bayesian updating, source reputation weighting, and decay functions for time-sensitive facts are on the design list.
- **Rejection criteria for entity promotion** -- the Cognee bridge currently promotes aggressively. It needs well-defined rejection thresholds: when should the system refuse to create a typed node from a low-confidence extraction?
- **Query language** -- beyond the current CLI, a structured query interface for temporal and provenance-aware queries.
- **Web interface** -- for visualization and interactive exploration of the knowledge graph.
- **Multi-device sync** -- while preserving local-first as the default mode.
- **Scale path** -- MacBook Pro M2 to NVIDIA DGX Spark to Railway (cloud deployment).

### Not Planned

- Replacing Obsidian/Notion for casual note-taking. This is infrastructure for knowledge that needs to be reliable, not a general-purpose writing tool.
- SaaS product. If this becomes useful to others, distribution looks like open-source software with optional hosted infrastructure, not a subscription service with your knowledge as the product.

---

## The Wittgenstein Bit

The system models the structure of knowledge itself: what it means to *know* something, how confidence relates to source, how facts change over time, how the relationship between two concepts has semantics that matter.

This is applied epistemology with a CLI. It takes the question "how do you know what you know?" and turns it into a queryable data model.

The name is honest about the ambition and the scale. *Kilo* -- a thousand. A prefix for measured things. *Synthesis* -- the combination of components into a connected whole. A thousand pieces of knowledge, connected with enough metadata to reason about their reliability. Not a second brain. A first-class knowledge system.
