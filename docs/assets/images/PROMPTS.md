# Image Generation Prompts

Prompts used to generate the architecture diagram images for [`docs/architecture.md`](../../architecture.md).
Mermaid source charts preserved in [`../mermaid/`](../mermaid/).

Generated: 2025-02-08

---

## architecture.png

> System Architecture — CLI, storage, inference, and knowledge layer relationships.

```text
A high-fidelity 3D isometric infographic showing a local-first AI knowledge system. Four transparent layered tiers: bottom tier 'PostgreSQL + pgvector' with database cylinder icons, second tier 'Redis Cache' with key-value pair glyphs, third tier 'llama.cpp Inference' with two GPU chips labeled 'LLM :8080' and 'Embed :8081', top tier 'kilo CLI' with a terminal prompt icon. Glowing data streams connect all layers bidirectionally. A side module labeled 'Cognee Knowledge Layer' feeds triples into the database tier. Dark-mode aesthetic with neon teal and electric purple accents. Sharp sans-serif typography. Include the text 'kilo-synthesis' in a bold modern font. 4K resolution, professional tech-noir style.
```

---

## service-startup.png

> Service Startup Flow — sequential boot with health checks.

```text
A high-fidelity 3D isometric flowchart showing a sequential service boot process. Four checkpoints arranged vertically: 'PostgreSQL :5432' at the bottom with a green health-check ring, 'Redis :6379' above it, 'LLM Server :8080' with a spinning model-load indicator, 'Embedding Server :8081' at the top. Each checkpoint has a branching diamond: 'Already running?' routes to a green bypass, 'No' routes to a startup sequence with a polling animation. A final verification node at the top glows green labeled 'System Ready'. Dark-mode aesthetic with neon green status indicators and amber warning states. Sharp sans-serif typography. Include the text 'kilo start' in a bold monospace font. 4K resolution, professional tech-noir style.
```

---

## dataflow.png

> Data Flow — ingestion pipeline from raw documents to queryable knowledge.

```text
A high-fidelity 3D isometric horizontal pipeline infographic. Left side: a glowing document icon labeled 'Raw Document' feeds into a chunking stage. Center: three transparent processing chambers labeled 'Triple Extraction', 'Type Resolution + Validation', and 'Provenance Stamping', connected by neon data streams carrying subject-predicate-object triples. Right side: two output paths diverge—one into a graph database icon labeled 'Graph Tables' and one into a vector grid labeled 'HNSW Index'—both converging into a synthesis node labeled 'RAG Answer'. Dark-mode aesthetic with neon orange extraction streams and cyan embedding streams. Sharp sans-serif typography. Include the text 'Knowledge Pipeline' in a bold modern font. 4K resolution, professional tech-noir style.
```

---

## memory-budget.png

> Memory Budget — 16 GB allocation across all components.

```text
A high-fidelity 3D isometric exploded pie chart showing memory allocation on a 16 GB Apple Silicon machine. Seven floating translucent wedges with neon edge-glow: 'Qwen3-4B LLM' 2.5 GB in electric blue, 'nomic-embed' 0.5 GB in cyan, 'PostgreSQL' 2.0 GB in teal, 'Redis' 1.0 GB in magenta, 'Cognee + Python' 2.0 GB in orange, 'macOS System' 4.0 GB in gray, 'Headroom' 4.0 GB in dim green. An Apple M2 chip silhouette sits beneath the chart. Dark-mode aesthetic with frosted glass material on each wedge. Sharp sans-serif typography. Include the text '16 GB Budget' in a bold modern font. 4K resolution, professional tech-noir style.
```

---

## scale-path.png

> Scale Path — MacBook Pro to DGX Spark to Railway.

```text
A high-fidelity 3D isometric roadmap infographic with three floating platform islands connected by glowing bridge paths. Left island: a MacBook Pro labeled 'Stage 1 · M2 · 16 GB' with miniature service icons on its screen. Center island: an NVIDIA DGX Spark cube labeled 'Stage 2 · 128 GB · 72B Models' radiating green compute light. Right island: a cloud platform with container pods labeled 'Stage 3 · Railway · Multi-tenant'. Neon arrows between islands labeled 'Same ports, same CLI'. Dark-mode aesthetic with neon blue, green, and purple gradients per stage. Sharp sans-serif typography. Include the text 'kilo-synthesis Scale Path' in a bold modern font. 4K resolution, professional tech-noir style.
```
