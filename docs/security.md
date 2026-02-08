# Security Model

Kilo-Synthesis is personal knowledge infrastructure running on local hardware. The threat model reflects this: the primary concerns are data integrity, tenant isolation for future multi-user support, and safe handling of data on external storage. This is not a web application exposed to the internet.

## Security Boundary

```mermaid
graph TB
    subgraph "Application Layer"
        CLI["kilo CLI"]
        API["FastAPI Services"]
        Goose["Goose AI Agent"]
    end

    subgraph "Database Layer (Security Enforcement)"
        RLS["PostgreSQL RLS Policies"]
        SV["Session Variable: app.current_tenant"]
        PG["PostgreSQL"]
    end

    subgraph "Storage Layer"
        EXT["External USB 3.x Drives"]
        PGDATA["pg_data/"]
        REDIS["redis_data/"]
        MODELS["models/"]
    end

    CLI --> API
    Goose --> API
    API -->|"SET app.current_tenant = ?"| SV
    SV --> RLS
    RLS --> PG
    PG --> PGDATA
    PG --> REDIS
    API --> MODELS
    PGDATA --> EXT
    REDIS --> EXT
    MODELS --> EXT

    style RLS fill:#c44,color:#fff
    style SV fill:#c44,color:#fff
```

Security enforcement happens at the **database layer**, not the application layer. Even if application code has a bug, RLS policies prevent cross-tenant data access.

## Row-Level Security (RLS)

All tenant-scoped tables enforce RLS via PostgreSQL policies. The mechanism:

1. Each request sets a session variable: `SET app.current_tenant = '<tenant_uuid>'`
2. RLS policies filter every SELECT, INSERT, UPDATE, and DELETE against `tenant_id = current_setting('app.current_tenant')::uuid`
3. No application code can bypass these policies -- they are enforced by the database engine itself

### Default Tenant

For single-user mode, a default tenant UUID is used. This avoids the need for authentication flows while still exercising the full RLS code path, so the transition to multi-tenant is seamless.

### Policy Example

```sql
CREATE POLICY tenant_isolation ON knowledge_nodes
    USING (tenant_id = current_setting('app.current_tenant')::uuid)
    WITH CHECK (tenant_id = current_setting('app.current_tenant')::uuid);
```

## Local-First Posture

- **No cloud dependency for core functionality.** LLM inference runs locally via llama.cpp. PostgreSQL and Redis run on the local machine. No external API calls are required for ingestion, querying, or reasoning.
- **Optional cloud LLMs** (e.g., Claude via Goose) are used for development assistance, not for runtime data processing.
- **No telemetry, no analytics, no phone-home behavior.**

## Data at Rest

Data lives on external USB 3.x drives:

- `pg_data/` -- PostgreSQL data directory
- `redis_data/` -- Redis persistence (RDB + AOF)
- `models/` -- GGUF model files for llama.cpp

The drives are encrypted at the OS level (FileVault on macOS). The application does not implement its own encryption layer -- that would add complexity without meaningful security benefit given the threat model.

**Risk**: If a drive is unmounted or disconnected, services that depend on it will fail. This is by design -- data unavailability is preferable to silent data loss.

## Secrets Management

- No secrets are committed to the repository
- Local configuration uses `.env` files (git-ignored)
- API keys for optional cloud services (Anthropic, OpenAI) are stored in `.env`
- Database credentials are local-only (no network exposure)

## Threat Model Summary

| Threat | Mitigation | Notes |
|--------|-----------|-------|
| Cross-tenant data leak | PostgreSQL RLS | Enforced at DB layer |
| Unauthorized access | Local-only services, no network exposure | Not internet-facing |
| Data loss | External drive redundancy, bi-temporal audit trail | Drives survive OS reinstalls |
| Secret exposure | `.env` files, git-ignored | No secrets in codebase |
| Supply chain attack | Pinned dependencies, `uv.lock` | Reviewed before update |
| Model tampering | SHA256 checksums for GGUF files | Verified on download |
