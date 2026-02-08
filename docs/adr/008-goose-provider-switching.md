# ADR-008: Goose Provider Switching via Environment Variables

**Status**: Accepted
**Date**: 2025-01-24

**Context**: Kilo-Synthesis uses Goose as an AI development agent. Different tasks benefit from different LLM providers: local models (via llama.cpp) for privacy-sensitive work and rapid iteration, cloud models (Claude Opus, GPT-4) for complex reasoning tasks. Switching providers by editing configuration files is error-prone and leaves dirty git state.

**Decision**: Implement provider switching through the `kilo` CLI using environment variables. `kilo goose local` sets environment variables to route Goose through the local llama.cpp server. `kilo goose opus` sets variables for Anthropic's Claude. No configuration files are modified -- the environment is set for the spawned Goose process only.

```bash
# Local inference
kilo goose local    # sets GOOSE_PROVIDER=llama, GOOSE_MODEL_URL=http://localhost:8080

# Cloud inference
kilo goose opus     # sets GOOSE_PROVIDER=anthropic, ANTHROPIC_API_KEY from .env
```

**Consequences**:

*Positive:*
- Clean CLI interface: one command to switch providers
- No file modifications, no git noise
- Environment variables are scoped to the child process (no global state pollution)
- Easy to add new providers (just add a new subcommand with the right env vars)

*Negative:*
- Environment variable management can be opaque (harder to debug than a config file)
- Must keep `.env` in sync with available providers
- Provider-specific parameters (temperature, max tokens) may need per-provider defaults
- Shell environment doesn't persist across terminal sessions (by design, but sometimes surprising)
