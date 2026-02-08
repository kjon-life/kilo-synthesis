# Jon H. Williams

**AI Architect -- Production Agentic Systems, Knowledge Infrastructure, API Security**

social@kjon.life | [linkedin.com/in/jonhwilliams](https://linkedin.com/in/jonhwilliams) | [github.com/kjon-life](https://github.com/kjon-life)

---

## The Current Work

**kilo-synthesis** is a local-first knowledge graph that treats personal knowledge the way an auditor treats a ledger: every entry is sourced, timestamped bi-temporally, and queryable against a typed ontology.

The system runs entirely on a MacBook Pro M2. PostgreSQL 18 with pgvector for hybrid retrieval (HNSW vector indexes + typed graph traversal), Redis for state management, llama.cpp for local inference (Qwen3-4B + Nomic embeddings). Bi-temporal versioning via a custom `version_ontology_node()` PostgreSQL function chains every fact across valid time and transaction time. Provenance tracking with confidence scoring on every node. Row-level security at the database layer. No cloud dependency for core operations.

This project is the synthesis of 14 years of enterprise systems discipline and 13 months of intensive AI systems work. It's also the fifth attempt. The first four prototypes -- spanning RAG pipelines, vector-only approaches, generic graph stores, and conversation-first architectures -- each failed for specific, instructive reasons. The common failure: treating knowledge as content rather than infrastructure. kilo-synthesis treats it as infrastructure.

9 architecture decision records document the reasoning. ~1,700 lines of Python. Alpha.

---

## What I Build

**Production agentic systems.** Not demos. Systems with state management, context engineering, tool orchestration, error recovery, and verification loops. The gap between a working LLM call and a production AI system is the same gap between a script and a service -- it's all the infrastructure you don't see in the tutorial.

**API security tooling.** Scan orchestration, spec validation at scale, SDK development with real coverage requirements. This is the current day job.

**Knowledge infrastructure.** Typed ontologies, bi-temporal modeling, provenance-tracked graphs, hybrid retrieval systems. This is the current obsession.

---

## Technical Profile

**Languages:** Python 3+ (primary), JavaScript/TypeScript, SQL, Bash, Rust (growing -- the right tool for the systems-level work I keep running into)

**AI/ML stack:** Claude Code (daily driver, 13+ months), agentic workflow architecture, context engineering, LLM integration patterns, DSPy, RAG, knowledge graphs, vector search (pgvector/HNSW)

**Infrastructure:** PostgreSQL (deep -- bi-temporal modeling, RLS, custom functions, pgvector tuning), Redis, Docker, AWS, GitHub Actions, Helm, Kubernetes, Linux, llama.cpp

**API & Security:** API development and security testing, spec validation pipelines, enterprise SDK design, event-driven architecture

---

## Experience

### kilo-synthesis -- Future Open Source (2025-Present)
Production knowledge graph with AI harness. Bi-temporal modeling over typed ontology. Provenance tracking with confidence scoring. Local-first on constrained hardware. PostgreSQL, pgvector, Redis, llama.cpp. 9 ADRs. The architecture is the argument.

### APIsec.ai -- Solutions Architect (Oct 2024-Present)
AI-native scan orchestration for API security testing. Built spec validation pipeline processing 150+ specs/week. Enterprise Python SDK at 95% test coverage. CLI toolkit for internal and customer-facing workflows. Security-domain work: understanding attack surfaces, validation pipelines, automated testing at scale.

### Contract AI Engineering (2021-2024)
**Bear Creek AI:** Azure OpenAI integration for knowledge management systems. Production LLM pipelines before the tooling existed to make it easy.
**GhostDrive:** Web3 storage infrastructure.

### Aurea Software -- Solutions Architect (2019-2021)
92 enterprise accounts. $700K average contract value. Translating between technical architecture and business requirements across Fortune 100 accounts in regulated industries.

### The Hackett Group -- Senior Solutions Manager (2013-2018)
Oracle HPCM cost allocations engine for a $140B biotech. Disaster recovery architecture for dual data centers. Enterprise systems at the scale where rigor isn't optional.

### Founder -- Atlanta Startup
Built and led a 14-person team to $5M ARR. The experience of building from zero, hiring, shipping, and maintaining revenue changes how you think about every system you touch afterward.

---

## Education

BS Information Technology, American InterContinental University -- Cum Laude, 3.63 GPA

---

## By the Numbers

- **3,700 hours** in 13 months on AI systems: Claude Desktop to Claude Code to workflow automation to 4 failed prototypes to kilo-synthesis
- **14 years** enterprise systems across Fortune 100 accounts and regulated industries
- **150+ API specs/week** validated through automated pipeline at APIsec
- **95% test coverage** on enterprise Python SDK
- **5 prototypes** before the architecture was right -- the failures are part of the engineering record
