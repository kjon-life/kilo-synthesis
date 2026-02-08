# ADR-006: Idle Timeout for LLM Startup Detection

**Status**: Accepted
**Date**: 2025-01-22

**Context**: llama.cpp server startup time varies dramatically based on model size: a 7B Q4 model loads in seconds, while a 70B Q5 model on an external HDD can take several minutes. A fixed wall-clock timeout (e.g., "fail after 120 seconds") is either too aggressive for large models or too lenient for detecting actual hangs. We need a startup detection mechanism that works for any model size.

**Decision**: Use an idle timeout of 60 seconds instead of a wall-clock timeout. Monitor llama.cpp's log output during startup. As long as new log lines appear within the 60-second window (indicating model layer loading progress), the startup is considered healthy. If 60 seconds pass with no new output, the process is considered hung and is killed.

**Consequences**:

*Positive:*
- Works for any model size without configuration changes
- Detects actual hangs (no output = stuck) rather than penalizing slow-but-progressing loads
- Self-documenting: the log stream shows exactly what's happening during startup
- No need to maintain per-model timeout tables

*Negative:*
- Slightly more complex monitoring logic than a simple `time.sleep()` + check
- Depends on llama.cpp producing regular log output during loading (true for all current versions, but could break if upstream changes logging behavior)
- A model that loads one very large layer with >60s between log lines would be falsely killed (not observed in practice)
