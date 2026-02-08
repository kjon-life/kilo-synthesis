# ADR-001: External USB 3.x Drives for Data Storage

**Status**: Accepted
**Date**: 2025-01-15

**Context**: Kilo-Synthesis stores large volumes of data: PostgreSQL databases, Redis persistence files, and GGUF model files (7B-70B parameter models, 4-50 GB each). The Mac's internal SSD has limited capacity and shares I/O with the OS. Data stored on the internal drive is lost or requires migration during OS reinstalls.

**Decision**: Store PostgreSQL data directories, Redis persistence (RDB + AOF), and LLM model files on external USB 3.x drives. Configure services to use mount-point paths (e.g., `/Volumes/KiloData/pg_data/`). Paths are set via environment variables so each machine can use its own layout.

**Consequences**:

*Positive:*
- Effectively unlimited storage capacity (swap drives as needed)
- Data survives OS reinstalls and hardware swaps
- Dedicated I/O bandwidth for database operations
- Easy backup: clone the drive

*Negative:*
- Services fail immediately if a drive is unmounted or disconnected
- USB 3.x throughput (~500 MB/s) is lower than NVMe SSD (~3.5 GB/s)
- Spinning disks add latency for random reads (mitigated by tuning HNSW parameters; see ADR-009)
- Requires `kilo doctor` health checks to verify mount state before starting services
