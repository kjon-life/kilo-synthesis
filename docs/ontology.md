# Typed Ontology System

> This is the difference between a filesystem and a database. Generic graphs give you flexibility at the cost of queryability. Typed ontology gives you both.

---

## Design Philosophy

Most personal knowledge tools treat everything as a note with links. That is a property graph with no schema -- flexible, but you cannot ask structured questions against it. "Show me every belief I changed in the last year" is impossible when beliefs, facts, and bookmarks are all just "nodes."

Kilo's ontology imposes type discipline on personal knowledge. Every node has an entity class. Every edge has a relationship class. Every fact carries two timestamps (when it was true, when we recorded it) and a provenance chain (where it came from, how confident we are). The schema is strict enough to query but loose enough that an AI extraction pipeline can populate it without human curation.

The three properties that make this work:

1. **Typed nodes** -- you can filter and aggregate by kind (all Skills, all Decisions, all Projects)
2. **Classified edges** -- you can traverse by relationship semantics (causal chains, temporal sequences, epistemic support)
3. **Bi-temporal provenance** -- you can distinguish what you knew from when you knew it, and trace every fact to its source

---

## Entity Type Hierarchy

Five base classes partition the knowledge space. Each base class groups entity types that share structural properties and query patterns.

```mermaid
graph TD
    ON["Ontology Node"]

    ON --> ID["Identity"]
    ON --> KN["Knowledge"]
    ON --> AR["Artifact"]
    ON --> EV["Event"]
    ON --> TM["Temporal"]

    ID --> P["Person"]
    ID --> O["Organization"]

    KN --> CO["Concept"]
    KN --> SK["Skill"]
    KN --> BL["Belief"]

    AR --> DO["Document"]
    AR --> CD["Code"]
    AR --> DS["Dataset"]

    EV --> DE["Decision"]
    EV --> MI["Milestone"]
    EV --> IN["Interaction"]

    TM --> GO["Goal"]
    TM --> PR["Project"]
    TM --> PE["Period"]

    style ON fill:#1a1a2e,stroke:#e94560,color:#fff
    style ID fill:#16213e,stroke:#0f3460,color:#fff
    style KN fill:#16213e,stroke:#0f3460,color:#fff
    style AR fill:#16213e,stroke:#0f3460,color:#fff
    style EV fill:#16213e,stroke:#0f3460,color:#fff
    style TM fill:#16213e,stroke:#0f3460,color:#fff

    style P fill:#0f3460,stroke:#533483,color:#fff
    style O fill:#0f3460,stroke:#533483,color:#fff
    style CO fill:#0f3460,stroke:#533483,color:#fff
    style SK fill:#0f3460,stroke:#533483,color:#fff
    style BL fill:#0f3460,stroke:#533483,color:#fff
    style DO fill:#0f3460,stroke:#533483,color:#fff
    style CD fill:#0f3460,stroke:#533483,color:#fff
    style DS fill:#0f3460,stroke:#533483,color:#fff
    style DE fill:#0f3460,stroke:#533483,color:#fff
    style MI fill:#0f3460,stroke:#533483,color:#fff
    style IN fill:#0f3460,stroke:#533483,color:#fff
    style GO fill:#0f3460,stroke:#533483,color:#fff
    style PR fill:#0f3460,stroke:#533483,color:#fff
    style PE fill:#0f3460,stroke:#533483,color:#fff
```

**Why these five?** They answer five different questions about a person's knowledge:

| Base Class | Question | Example Query |
|---|---|---|
| **Identity** | Who is involved? | "People I learned Python from" |
| **Knowledge** | What do I understand? | "Beliefs I held in 2024 that changed" |
| **Artifact** | What have I produced? | "Documents related to API security" |
| **Event** | What happened? | "Decisions that led to the current architecture" |
| **Temporal** | What spans time? | "Active projects and their goals" |

---

## Edge Class Taxonomy

Edges are not freeform strings. Six edge classes constrain relationships into semantically queryable categories. Each class defines how to traverse it and what inferences the system can draw.

```mermaid
graph LR
    EC["Edge Classes"]

    EC --- ST["Structural"]
    EC --- SE["Semantic"]
    EC --- CA["Causal"]
    EC --- TE["Temporal"]
    EC --- PE["Personal"]
    EC --- EP["Epistemic"]

    ST --- ST1["is_a"]
    ST --- ST2["part_of"]
    ST --- ST3["contains"]

    SE --- SE1["relates_to"]
    SE --- SE2["similar_to"]
    SE --- SE3["contrasts_with"]

    CA --- CA1["causes"]
    CA --- CA2["enables"]
    CA --- CA3["blocks"]

    TE --- TE1["precedes"]
    TE --- TE2["follows"]
    TE --- TE3["during"]

    PE --- PE1["knows"]
    PE --- PE2["learned_from"]
    PE --- PE3["taught"]

    EP --- EP1["supports"]
    EP --- EP2["contradicts"]
    EP --- EP3["corroborates"]

    style EC fill:#1a1a2e,stroke:#e94560,color:#fff
    style ST fill:#16213e,stroke:#0f3460,color:#fff
    style SE fill:#16213e,stroke:#0f3460,color:#fff
    style CA fill:#16213e,stroke:#0f3460,color:#fff
    style TE fill:#16213e,stroke:#0f3460,color:#fff
    style PE fill:#16213e,stroke:#0f3460,color:#fff
    style EP fill:#16213e,stroke:#0f3460,color:#fff

    style ST1 fill:#0f3460,stroke:#533483,color:#fff
    style ST2 fill:#0f3460,stroke:#533483,color:#fff
    style ST3 fill:#0f3460,stroke:#533483,color:#fff
    style SE1 fill:#0f3460,stroke:#533483,color:#fff
    style SE2 fill:#0f3460,stroke:#533483,color:#fff
    style SE3 fill:#0f3460,stroke:#533483,color:#fff
    style CA1 fill:#0f3460,stroke:#533483,color:#fff
    style CA2 fill:#0f3460,stroke:#533483,color:#fff
    style CA3 fill:#0f3460,stroke:#533483,color:#fff
    style TE1 fill:#0f3460,stroke:#533483,color:#fff
    style TE2 fill:#0f3460,stroke:#533483,color:#fff
    style TE3 fill:#0f3460,stroke:#533483,color:#fff
    style PE1 fill:#0f3460,stroke:#533483,color:#fff
    style PE2 fill:#0f3460,stroke:#533483,color:#fff
    style PE3 fill:#0f3460,stroke:#533483,color:#fff
    style EP1 fill:#0f3460,stroke:#533483,color:#fff
    style EP2 fill:#0f3460,stroke:#533483,color:#fff
    style EP3 fill:#0f3460,stroke:#533483,color:#fff
```

**Edge class semantics:**

| Class | Traversal Meaning | Inference Rule |
|---|---|---|
| **Structural** | Composition and taxonomy | Transitive: if A `part_of` B and B `part_of` C, then A `part_of` C |
| **Semantic** | Conceptual proximity | Symmetric: if A `similar_to` B, then B `similar_to` A |
| **Causal** | Cause and effect chains | Directional: if A `causes` B and B `causes` C, then A indirectly causes C |
| **Temporal** | Ordering in time | Transitive and anti-symmetric: if A `precedes` B, then B does not precede A |
| **Personal** | Human relationships to knowledge | Directional: `learned_from` implies the source `taught` (inversible) |
| **Epistemic** | Evidence relationships | `contradicts` is symmetric; `supports` is directional |

---

## Bi-Temporal Model

Every ontology node carries two independent time axes. This is not a convenience -- it is the foundation for answering "what did I believe then?" versus "what do I know now?"

```mermaid
graph TB
    subgraph "Valid Time Axis"
        direction LR
        VT["When the fact was true in reality"]
        VF["valid_from: date"]
        VTO["valid_to: date | null"]
        VT --- VF
        VT --- VTO
    end

    subgraph "Transaction Time Axis"
        direction LR
        TT["When the system recorded the fact"]
        CA["created_at: timestamp"]
        TT --- CA
    end

    subgraph "Version Chain"
        direction LR
        V1["v1: Belief<br/>valid: 2023-01 to 2024-06<br/>created: 2023-01-15"]
        V2["v2: Belief<br/>valid: 2024-06 to null<br/>created: 2024-06-20"]
        V1 -->|"superseded_by"| V2
    end

    style VT fill:#16213e,stroke:#e94560,color:#fff
    style VF fill:#0f3460,stroke:#533483,color:#fff
    style VTO fill:#0f3460,stroke:#533483,color:#fff
    style TT fill:#16213e,stroke:#e94560,color:#fff
    style CA fill:#0f3460,stroke:#533483,color:#fff
    style V1 fill:#1a1a2e,stroke:#e94560,color:#fff
    style V2 fill:#1a1a2e,stroke:#0f3460,color:#fff
```

### How versioning works

The `version_ontology_node()` function chains node versions:

1. Set `valid_to` on the current version to the current date
2. Create a new node with `valid_from` set to the current date, `valid_to` set to `null` (open-ended)
3. Link old to new with a `superseded_by` edge
4. The old node is not deleted -- it becomes part of the historical record

**Example: A belief changing over time**

```
2023-01:  "Microservices are the right architecture for most teams"
          valid_from=2023-01, valid_to=null, confidence=0.8

2024-06:  Experience contradicts this. version_ontology_node() fires.
          Old: valid_to=2024-06 (closed)
          New: "Monoliths-first, extract services when proven necessary"
                valid_from=2024-06, valid_to=null, confidence=0.9
```

Both versions persist. Query "beliefs as of 2023-03" returns the microservices belief. Query "current beliefs" returns monoliths-first. The version chain records intellectual evolution, not just current state.

**Why bi-temporal matters:** Single-timestamp systems conflate "when did the system learn this?" with "when was this true?" A document ingested today might describe events from 2019. Without valid time, the graph cannot distinguish recent discoveries about old events from genuinely recent events.

---

## Provenance Model

Every fact in the graph has a source. Provenance is not metadata bolted on after the fact -- it is a first-class property of every node, because confidence without traceability is just opinion.

```mermaid
graph TB
    subgraph "Source Types"
        UI["user_input<br/>Direct human assertion"]
        DI["document_ingestion<br/>Extracted from file"]
        CV["conversation<br/>Emerged in dialogue"]
        IF["inference<br/>System-derived"]
        WS["web_scrape<br/>Pulled from URL"]
        EA["external_api<br/>Third-party data"]
    end

    subgraph "Confidence Scale"
        direction LR
        C0["0.0<br/>Unverified"]
        C3["0.3<br/>Inferred"]
        C5["0.5<br/>Single source"]
        C7["0.7<br/>Corroborated"]
        C9["0.9<br/>Multi-source"]
        C10["1.0<br/>Axiomatic"]
        C0 ~~~ C3 ~~~ C5 ~~~ C7 ~~~ C9 ~~~ C10
    end

    subgraph "Provenance Chain"
        N["Ontology Node"]
        SR["source_ref: URI"]
        ST["source_type: enum"]
        CF["confidence: float"]
        N --- SR
        N --- ST
        N --- CF
    end

    UI --> N
    DI --> N
    CV --> N
    IF --> N
    WS --> N
    EA --> N

    style N fill:#1a1a2e,stroke:#e94560,color:#fff
    style SR fill:#0f3460,stroke:#533483,color:#fff
    style ST fill:#0f3460,stroke:#533483,color:#fff
    style CF fill:#0f3460,stroke:#533483,color:#fff

    style UI fill:#16213e,stroke:#0f3460,color:#fff
    style DI fill:#16213e,stroke:#0f3460,color:#fff
    style CV fill:#16213e,stroke:#0f3460,color:#fff
    style IF fill:#16213e,stroke:#0f3460,color:#fff
    style WS fill:#16213e,stroke:#0f3460,color:#fff
    style EA fill:#16213e,stroke:#0f3460,color:#fff

    style C0 fill:#8b0000,stroke:#533483,color:#fff
    style C3 fill:#8b4500,stroke:#533483,color:#fff
    style C5 fill:#8b8b00,stroke:#533483,color:#fff
    style C7 fill:#4a8b00,stroke:#533483,color:#fff
    style C9 fill:#008b4a,stroke:#533483,color:#fff
    style C10 fill:#006400,stroke:#533483,color:#fff
```

### Confidence heuristics

Confidence is not subjective. It follows source-type defaults that can be overridden:

| Source Type | Default Confidence | Rationale |
|---|---|---|
| `user_input` | 0.8 | Human assertion, likely reliable but memory-dependent |
| `document_ingestion` | 0.6 | Extracted text, may lose context |
| `conversation` | 0.5 | Emergent insight, needs validation |
| `inference` | 0.4 | System-derived, may be wrong |
| `web_scrape` | 0.3 | Unvetted external content |
| `external_api` | 0.5 | Structured but third-party |

Confidence compounds through epistemic edges: a node `corroborated` by three independent sources gets a boosted confidence score. A node `contradicted` by a higher-confidence node gets flagged for review.

---

## Sample Knowledge Graph

This is not a toy example. This is what a real slice of a person's knowledge graph looks like -- a software engineer who learned Rust, made an architectural decision, and is working on a project.

```mermaid
graph TB
    KJ["Person<br/><b>KJ</b><br/><i>Identity</i>"]
    RS["Skill<br/><b>Rust</b><br/><i>Knowledge</i>"]
    TM["Person<br/><b>Tim McNamara</b><br/><i>Identity</i>"]
    RIA["Document<br/><b>Rust in Action</b><br/><i>Artifact</i>"]
    WA["Concept<br/><b>WASM Portability</b><br/><i>Knowledge</i>"]
    AD["Decision<br/><b>Adopt Rust for CLI tools</b><br/><i>Event</i>"]
    KS["Project<br/><b>kilo-synthesis</b><br/><i>Temporal</i>"]
    SP["Belief<br/><b>Systems programming<br/>needs memory safety</b><br/><i>Knowledge</i>"]

    KJ -->|"learned_from<br/><i>Personal</i>"| TM
    TM -->|"authored<br/><i>Structural</i>"| RIA
    KJ -->|"knows<br/><i>Personal</i>"| RS
    RIA -->|"teaches<br/><i>Personal</i>"| RS
    RS -->|"enables<br/><i>Causal</i>"| WA
    WA -->|"causes<br/><i>Causal</i>"| AD
    AD -->|"during<br/><i>Temporal</i>"| KS
    SP -->|"supports<br/><i>Epistemic</i>"| AD
    KJ -->|"part_of<br/><i>Structural</i>"| KS

    style KJ fill:#16213e,stroke:#e94560,color:#fff
    style RS fill:#1a1a2e,stroke:#0f3460,color:#fff
    style TM fill:#16213e,stroke:#e94560,color:#fff
    style RIA fill:#0f3460,stroke:#533483,color:#fff
    style WA fill:#1a1a2e,stroke:#0f3460,color:#fff
    style AD fill:#533483,stroke:#e94560,color:#fff
    style KS fill:#0f3460,stroke:#e94560,color:#fff
    style SP fill:#1a1a2e,stroke:#0f3460,color:#fff
```

**Reading this graph:**

- KJ `learned_from` Tim McNamara (Personal edge) -- who `authored` Rust in Action (Structural edge)
- That book `teaches` Rust (Personal edge) -- which KJ `knows` (Personal edge)
- Knowing Rust `enables` understanding of WASM Portability (Causal edge) -- which `causes` the decision to adopt Rust for CLI tools (Causal edge)
- That decision happens `during` the kilo-synthesis project (Temporal edge)
- The belief that systems programming needs memory safety `supports` that decision (Epistemic edge)

Every node here has a provenance: KJ is `user_input` (confidence 1.0), Tim McNamara is `document_ingestion` from a book reference (confidence 0.7), the WASM portability concept is `inference` derived from learning Rust (confidence 0.5).

---

## Cognee Bridge Pattern

Cognee performs generic entity and relationship extraction from unstructured text. The bridge pattern transforms these raw extractions into typed ontology nodes. Without this bridge, we would have a bag of strings. With it, every extracted entity gets classified, typed, and linked back to its source.

```mermaid
flowchart LR
    subgraph "Cognee Extraction"
        RAW["Raw Text Input"]
        CE["Cognee Engine"]
        GN["graph_nodes[]<br/>Untyped entities<br/>and relationships"]
        RAW --> CE --> GN
    end

    subgraph "Classification"
        CL["Entity Classifier"]
        BC["Base Class Assignment<br/>Identity | Knowledge |<br/>Artifact | Event | Temporal"]
        TP["Type Assignment<br/>Person | Concept |<br/>Document | Decision | ..."]
        GN --> CL --> BC --> TP
    end

    subgraph "Ontology Promotion"
        ON["Create OntologyNode"]
        PV["Attach Provenance<br/>source_type: document_ingestion<br/>confidence: 0.4-0.6"]
        BT["Set Bi-Temporal<br/>valid_from: extracted date<br/>created_at: now()"]
        TP --> ON --> PV --> BT
    end

    subgraph "Source Linking"
        SR["source_ref link<br/>back to Cognee<br/>graph_node ID"]
        BT --> SR
    end

    style RAW fill:#1a1a2e,stroke:#e94560,color:#fff
    style CE fill:#16213e,stroke:#0f3460,color:#fff
    style GN fill:#0f3460,stroke:#533483,color:#fff
    style CL fill:#16213e,stroke:#e94560,color:#fff
    style BC fill:#0f3460,stroke:#533483,color:#fff
    style TP fill:#0f3460,stroke:#533483,color:#fff
    style ON fill:#1a1a2e,stroke:#e94560,color:#fff
    style PV fill:#16213e,stroke:#0f3460,color:#fff
    style BT fill:#16213e,stroke:#0f3460,color:#fff
    style SR fill:#1a1a2e,stroke:#0f3460,color:#fff
```

### The bridge in detail

1. **Cognee extraction** -- Cognee ingests raw text (documents, conversations, web pages) and produces `graph_nodes[]`: untyped entities with freeform relationships. These are useful but structurally flat.

2. **Classification** -- The entity classifier maps each Cognee node against the five base classes. A person name maps to `Identity > Person`. A technology term maps to `Knowledge > Concept` or `Knowledge > Skill`. A date-anchored event maps to `Event > Decision` or `Event > Milestone`. Classification uses both the entity text and its surrounding context from the source document.

3. **Type assignment** -- Within the base class, the specific entity type is assigned. This determines which fields the node carries (a Person has different properties than a Concept).

4. **Ontology promotion** -- A full `OntologyNode` is created with provenance attached. Source type is `document_ingestion` for file-based extraction, `conversation` for dialogue extraction. Default confidence ranges from 0.4 (ambiguous classification) to 0.6 (clear match). Confidence rises if corroborated by other sources.

5. **Bi-temporal assignment** -- `valid_from` is set to whatever date can be extracted from the source material. If no date is evident, `valid_from` defaults to the document's creation date. `created_at` is always `now()`.

6. **Source linking** -- The new ontology node carries a `source_ref` pointing back to the original Cognee `graph_node` ID. This is a permanent link. If someone asks "where did this fact come from?", the system follows `source_ref` back to the exact Cognee extraction, which itself points to the source document and character offset.

### Why the bridge exists

Without it, Cognee gives you a generic property graph -- useful for RAG retrieval, but not for structured queries. The bridge is where generic extraction becomes typed knowledge. It is the point where "some text mentioned Rust" becomes a `Skill` node with provenance, temporal bounds, and classified edges to related concepts.

---

## Node Schema Summary

Every ontology node, regardless of type, carries this base structure:

```
OntologyNode {
    id:            UUID
    entity_type:   enum (Person | Organization | Concept | Skill | Belief |
                         Document | Code | Dataset | Decision | Milestone |
                         Interaction | Goal | Project | Period)
    base_class:    enum (Identity | Knowledge | Artifact | Event | Temporal)
    name:          string
    properties:    map<string, any>     -- type-specific fields

    -- Bi-temporal
    valid_from:    date
    valid_to:      date | null           -- null = currently valid
    created_at:    timestamp

    -- Provenance
    source_type:   enum (user_input | document_ingestion | conversation |
                         inference | web_scrape | external_api)
    source_ref:    URI | null            -- link to origin
    confidence:    float [0.0, 1.0]

    -- Versioning
    version:       integer
    superseded_by: UUID | null           -- link to next version
}
```

Every edge carries:

```
OntologyEdge {
    id:            UUID
    source_id:     UUID                  -- from node
    target_id:     UUID                  -- to node
    edge_class:    enum (Structural | Semantic | Causal | Temporal |
                         Personal | Epistemic)
    edge_type:     string                -- specific type within class
    properties:    map<string, any>
    confidence:    float [0.0, 1.0]
    source_ref:    URI | null
    created_at:    timestamp
}
```

This schema is the contract between the extraction pipeline, the graph store, and the query interface. Every component speaks this language.
