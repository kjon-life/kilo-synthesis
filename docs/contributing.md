# Contributing to Kilo-Synthesis

Kilo-Synthesis is in **alpha**. The architecture is still solidifying. Contributions that help shape the foundation -- schema design, ingestion pipeline patterns, ontology modeling -- are particularly welcome.

## Development Environment Setup

### Prerequisites

- Python 3.12+
- [uv](https://docs.astral.sh/uv/) (do not use pip directly)
- PostgreSQL 16+ (with pgvector extension)
- Redis 7+
- llama.cpp (for local LLM inference)
- External USB 3.x drive mounted for data directories (or symlinked for development)

### Getting Started

```bash
# Clone the repository
git clone https://github.com/kjon-life/kilo-synthesis.git
cd kilo-synthesis

# Install dependencies
uv sync

# Copy environment template and configure
cp .env.example .env
# Edit .env with your local paths and settings

# Verify the setup
uv run kilo doctor
```

### External Drive Configuration

Production data lives on external drives. For development, you can either:
- Mount the same drive structure
- Create local directories and symlink them
- Override paths in `.env`

See [ADR-001](adr/001-external-drives.md) for the rationale.

## Code Style

### Python

- **Version**: 3.12+ (use modern syntax: `type` statements, `match/case`, `X | Y` unions)
- **Package manager**: `uv` exclusively. `uv add <package>` for dependencies, `uv sync` to install.
- **Linting**: `ruff` with line length 120
- **Type checking**: `mypy` in strict mode
- **Formatting**: `ruff format`

```bash
# Run all quality checks
uv run ruff check .
uv run ruff format --check .
uv run mypy .
```

### SQL

- Use explicit column lists (no `SELECT *`)
- All tenant-scoped tables must include `tenant_id` and RLS policies
- Bi-temporal columns (`valid_from`, `valid_to`, `tx_from`, `tx_to`) on knowledge tables

### Naming Conventions

- Python: `snake_case` for functions/variables, `PascalCase` for classes
- Database: `snake_case` for tables and columns
- CLI commands: `kebab-case` (e.g., `kilo ingest-file`)

## Testing

```bash
# Unit tests
uv run pytest tests/unit/

# Integration tests (requires running PostgreSQL and Redis)
uv run pytest tests/integration/

# Specific test file
uv run pytest tests/unit/test_ontology.py -v
```

- Write unit tests for pure logic (ontology mapping, temporal queries, parsing)
- Write integration tests for database interactions and service orchestration
- Use fixtures for database state; never rely on shared mutable test state

## Architectural Decisions

Significant design choices are recorded as Architecture Decision Records (ADRs) in `docs/adr/`.

### ADR Format

```markdown
# ADR-NNN: Title

**Status**: Proposed | Accepted | Deprecated | Superseded by ADR-XXX
**Date**: YYYY-MM-DD

**Context**: What prompted this decision.

**Decision**: What we decided.

**Consequences**: Tradeoffs -- both positive and negative.
```

If your contribution involves a meaningful architectural choice, write an ADR. Number it sequentially. Keep it concise and honest about tradeoffs.

## Pull Request Process

1. **Branch from `main`**: Use descriptive branch names (`feat/temporal-query-api`, `fix/rls-policy-gap`)
2. **Write tests**: PRs without tests for new behavior will be asked to add them
3. **Run quality checks**: `ruff check`, `ruff format --check`, `mypy`
4. **Write a clear PR description**: What changed, why, and how to verify
5. **One concern per PR**: Keep PRs focused. A schema change and a CLI feature are two PRs.

## What to Work On

Good first contributions:
- Improving test coverage for existing modules
- Documentation for setup edge cases
- ADRs for decisions you think need recording
- Schema migration scripts

Larger contributions (discuss in an issue first):
- New ingestion adapters
- Ontology schema changes
- Query planner modifications
- CLI command additions

## Communication

- Open an issue before starting significant work
- Keep discussion in GitHub issues and PRs
- Be specific about what you're proposing and why
