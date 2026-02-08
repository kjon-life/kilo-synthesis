# ADR-004: Bi-Temporal Data Model

**Status**: Accepted
**Date**: 2025-01-19

**Context**: Knowledge evolves. A fact that was true in January may be revised in March. For personal knowledge management, the question "what did I know at time T?" is as important as "what is currently true?" A standard `updated_at` timestamp conflates the time a fact was valid with the time it was recorded, making it impossible to reconstruct past knowledge states.

**Decision**: Adopt a bi-temporal model with two independent time dimensions:

- **Valid time** (`valid_from`, `valid_to`): When the fact was/is true in the real world
- **Transaction time** (`tx_from`, `tx_to`): When the fact was recorded/superseded in the system

Queries default to "current valid, current transaction" (the latest known truth). Historical queries can fix either or both dimensions.

**Consequences**:

*Positive:*
- Complete audit trail: no data is ever physically deleted, only logically superseded
- Supports "as-of" queries: reconstruct knowledge state at any point in time
- Enables "what changed between T1 and T2?" diff queries
- Natural fit for versioned ontology nodes and relationships

*Negative:*
- Schema complexity: every knowledge table needs four timestamp columns and appropriate indexing
- Storage overhead: superseded rows accumulate (mitigated by archival policies on external drives with ample storage)
- Query complexity: temporal predicates must be included in most queries (mitigated by views and query helpers)
- RLS policies must account for temporal columns to prevent information leakage through historical queries
