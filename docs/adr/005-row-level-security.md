# ADR-005: PostgreSQL Row-Level Security for Multi-Tenancy

**Status**: Accepted
**Date**: 2025-01-20

**Context**: Even though Kilo-Synthesis currently runs as a single-user system, designing for tenant isolation from the start avoids a painful retrofit later. The question is where to enforce isolation: application layer (WHERE clauses in every query), middleware (ORM-level filters), or database layer (PostgreSQL RLS).

**Decision**: Enforce tenant isolation via PostgreSQL Row-Level Security policies. Every tenant-scoped table has a `tenant_id` column and RLS policies that filter rows based on the session variable `app.current_tenant`. The application sets this variable at connection acquisition time.

```sql
-- Set tenant context for the session
SET app.current_tenant = 'a1b2c3d4-...';

-- RLS policy (applied automatically to all queries)
CREATE POLICY tenant_isolation ON knowledge_nodes
    USING (tenant_id = current_setting('app.current_tenant')::uuid)
    WITH CHECK (tenant_id = current_setting('app.current_tenant')::uuid);
```

**Consequences**:

*Positive:*
- Security enforcement at the database engine level -- application bugs cannot bypass it
- All SQL tools (psql, pgAdmin, migration scripts) respect the same policies
- Single-user mode works by setting a default tenant UUID; no special cases needed
- Future multi-user support requires only authentication, not a security model rewrite

*Negative:*
- Session variable management adds complexity to connection pooling (must SET on acquire, RESET on release)
- Superuser/migration scripts must explicitly bypass RLS (`SET ROLE`) -- easy to forget
- Debugging queries may return unexpected empty results if the tenant context is wrong
- Slight performance overhead from policy evaluation on every row operation (negligible for our scale)
