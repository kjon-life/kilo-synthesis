# ADR-002: llama.cpp Over Ollama

**Status**: Accepted
**Date**: 2025-01-16

**Context**: Local LLM inference is central to Kilo-Synthesis. The two main options for running GGUF models on macOS are Ollama (a managed runtime with an HTTP API) and llama.cpp (the underlying inference engine, used directly). Early prototyping used Ollama, but we repeatedly hit limitations: inability to control GPU layer offloading precisely, opaque context length defaults, and difficulty debugging inference issues.

**Decision**: Use llama.cpp directly via its CLI and server mode, bypassing Ollama. Manage model loading, GPU layer allocation (`-ngl`), context length (`-c`), and batch size (`-b`) through explicit command-line parameters controlled by the `kilo` CLI.

**Consequences**:

*Positive:*
- Full control over GPU layer offloading (critical for fitting models in Metal VRAM)
- Explicit context length and batch size configuration per model
- Direct access to llama.cpp logs for debugging quantization issues and token generation
- No abstraction layer hiding performance characteristics
- Can track llama.cpp releases and apply patches immediately

*Negative:*
- More manual configuration per model (no auto-detection of optimal settings)
- Must manage model file paths and server lifecycle ourselves
- No built-in model registry or pull mechanism (we handle downloads and checksums)
- Steeper learning curve for contributors unfamiliar with llama.cpp flags
