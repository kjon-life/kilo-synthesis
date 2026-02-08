# ADR-007: Log Overwrite on Service Start

**Status**: Accepted
**Date**: 2025-01-22

**Context**: During active development, log files accumulate rapidly. Tailing a log file that contains output from previous runs makes it harder to isolate the current session's behavior. The question is whether to append (preserving history) or overwrite (clean slate on each start).

**Decision**: Open log files in write mode (`w`) on each service start, overwriting the previous contents. Each start gets a clean log file. This applies to development mode only.

**Consequences**:

*Positive:*
- Clean debugging: `tail -f` always shows the current session's output from the beginning
- No confusion about which log lines belong to the current run
- No need for log rotation during development
- Smaller log files, faster reads

*Negative:*
- Previous session logs are lost on restart (acceptable during development)
- Not suitable for production: a production deployment would use append mode with logrotate
- Crash investigation requires reproducing the issue (can't look at "what happened last time" if the service was restarted)
- Must switch to append mode before any production-like deployment
