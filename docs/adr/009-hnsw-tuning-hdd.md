# ADR-009: HNSW Parameters Tuned for USB 3.x / HDD Latency

**Status**: Accepted
**Date**: 2025-01-25

**Context**: pgvector's HNSW index is the primary mechanism for approximate nearest neighbor search over embeddings. Default HNSW parameters are tuned for SSDs with sub-millisecond random read latency. Kilo-Synthesis stores PostgreSQL data on external USB 3.x drives, which may be spinning disks with 5-10ms random read latency. Using SSD-optimized parameters (high `m`, high `ef_construction`) on HDD storage causes excessive random I/O during both index construction and query time.

**Decision**: Use conservative HNSW parameters tuned for higher-latency storage:

- `m = 16` (connections per node; default is often 16-64)
- `ef_construction = 64` (build-time search breadth; default is often 128-200)

These values reduce the number of random reads during index traversal while maintaining acceptable recall for knowledge graph queries.

```sql
CREATE INDEX ON knowledge_embeddings
    USING hnsw (embedding vector_cosine_ops)
    WITH (m = 16, ef_construction = 64);
```

**Consequences**:

*Positive:*
- Manageable I/O load on USB 3.x / HDD storage
- Index construction completes in reasonable time for large collections
- Query latency stays within interactive bounds (~50-200ms for typical queries)
- Can increase parameters later if storage is upgraded to SSD

*Negative:*
- Estimated 5-10% lower recall compared to SSD-optimized settings (m=32, ef_construction=200)
- May need to compensate with higher `ef_search` at query time for precision-critical queries
- Not optimal for NVMe/SSD storage (would leave performance on the table)
- Requires re-indexing if parameters are changed
