# ADR-003: Cognee for Ingestion + Custom Ontology Tables

**Status**: Accepted
**Date**: 2025-01-18

**Context**: Kilo-Synthesis needs to ingest diverse document types (PDFs, markdown, web pages, code) and build a structured knowledge graph. Cognee provides a solid ingestion pipeline with chunking, embedding, and graph extraction. However, Cognee's built-in schema lacks support for our requirements: typed ontology nodes, bi-temporal versioning, row-level security, and custom relationship semantics.

**Decision**: Use Cognee for the ingestion pipeline (document parsing, chunking, embedding generation, initial graph extraction) and maintain custom PostgreSQL tables for the ontology layer (typed nodes, versioned relationships, RLS-enabled access control). Bridge the two via a `source_ref` column that links custom ontology records back to their Cognee-ingested source.

**Consequences**:

*Positive:*
- Leverage Cognee's mature document processing without reinventing parsing/chunking
- Custom ontology tables support typing, versioning, and RLS natively
- `source_ref` bridge enables provenance tracking from ontology nodes back to raw source
- Can evolve the ontology schema independently of Cognee's internal schema
- Clean separation: Cognee handles ingestion, custom tables handle knowledge modeling

*Negative:*
- Promotion pipeline complexity: data flows from Cognee staging tables into custom ontology tables via a promotion step
- Must maintain consistency between Cognee's graph and the custom ontology (eventual consistency is acceptable)
- Two sets of tables to understand and maintain
- Cognee upgrades may require migration adjustments in the promotion pipeline
