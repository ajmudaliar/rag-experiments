# Approaches

Three techniques that address the limitations of basic RAG, working together as preprocessing and runtime improvements.

```mermaid
flowchart TB
    subgraph Preprocessing["Preprocessing (Ingestion Time)"]
        A[Raw Documents]
        B[1. Synthetic Document Generation]
        C[2. Knowledge Schema / Graph]
        A --> B
        A --> C
    end

    subgraph Runtime["Runtime (Query Time)"]
        D[3. Agentic RAG Subagent]
    end

    B --> D
    C --> D
```

---

## 1. Synthetic Document Generation

### Concept

Instead of embedding raw text chunks, transform documents into structured Q&A pairs. The retriever then matches user queries against pre-generated questions.

### Pipeline

```mermaid
flowchart LR
    A[Raw Document] --> B[LLM Processing]
    B --> C[Q&A Pairs + Metadata]
    C --> D[Embedding]
    D --> E[(Vector Store)]
```

### What Gets Generated

For each chunk, extract:

```python
{
    "questions": ["What questions does this content answer?"],
    "entities": ["Products, features, concepts mentioned"],
    "keywords": ["Specific terms for exact matching"],
    "topics": ["High-level topic categories"],
    "summary": "One-line summary of the content",
    "source_chunk": "Original text (preserved)"
}
```

### Why It Works

| Problem | How Synthetic Docs Help |
|---------|------------------------|
| Semantic mismatch | Queries match generated questions, not raw text |
| Context loss | Summary and topics provide context |
| Quality variance | LLM acts as filter, only coherent info passes through |

### Considerations

- One-time LLM cost at ingestion (~$1/million tokens)
- Need to define "good" Q&A pairs for your domain
- May lose nuance—keep raw chunks as fallback

---

## 2. Knowledge Schema / Graph

### Concept

Create a structured index of what knowledge exists: topics, entities, coverage areas, with links back to source chunks.

### Architecture

```mermaid
flowchart TB
    subgraph L1[Level 1: Schema / Index]
        A[Knowledge Graph]
    end

    subgraph L2[Level 2: Synthetic Docs]
        B1[Q&A Pairs]
        B2[Q&A Pairs]
        B3[Q&A Pairs]
    end

    subgraph L3[Level 3: Raw]
        C1[Source Doc]
        C2[Source Doc]
        C3[Source Doc]
    end

    A -->|"topics, entities"| B1
    A -->|"topics, entities"| B2
    A -->|"topics, entities"| B3
    B1 -->|source| C1
    B2 -->|source| C2
    B3 -->|source| C3
```

### What the Schema Contains

```python
{
    "topics": {
        "authentication": {
            "subtopics": ["SSO", "OAuth", "API Keys"],
            "coverage": 15,  # number of chunks
            "sources": ["doc_1", "doc_3"]
        },
        "billing": {
            "subtopics": ["Plans", "Invoices", "Upgrades"],
            "coverage": 8,
            "sources": ["doc_2"]
        }
    },
    "entities": {
        "Enterprise Plan": {"mentions": 12, "related_topics": ["billing", "authentication"]},
        "SSO": {"mentions": 8, "related_topics": ["authentication"]}
    },
    "questions_answerable": [
        "How do I set up SSO?",
        "What's included in the Enterprise plan?"
    ]
}
```

### Why It Works

| Problem | How Schema Helps |
|---------|-----------------|
| No knowledge awareness | Agent sees what topics exist before searching |
| Can't clarify | Schema enables "Did you mean X or Y?" |
| No gap detection | Missing topics are visible in the schema |

### Multi-Level Retrieval

1. **Schema search** — Find relevant topics/entities
2. **Synthetic doc search** — Find specific Q&A pairs
3. **Raw chunk search** — Get original context if needed

---

## 3. Agentic RAG

### Concept

Replace direct retrieval calls with a dedicated search subagent that can reason about queries, refine them, and assess confidence.

### Architecture

```mermaid
flowchart TB
    Q[User Query]

    subgraph Subagent[RAG Subagent]
        S1[Query Analysis]
        S2[Refinement / Decomposition]
        S3[Knowledge Schema Lookup]
        S4[Multi-Level Search]
        S5[Confidence Assessment]
        S6[Gap Logging]
    end

    R[Response]

    Q --> S1
    S1 --> S2
    S2 --> S3
    S3 --> S4
    S4 --> S5
    S5 -->|confident| R
    S5 -->|uncertain| S6
    S6 --> R
```

### Subagent Behaviors

| Behavior | Description |
|----------|-------------|
| **Query refinement** | Rewrites ambiguous queries for better retrieval |
| **Query decomposition** | Breaks complex questions into focused subqueries |
| **Clarification** | Asks user for more context when needed |
| **Schema-aware search** | Uses knowledge graph to navigate |
| **Confidence scoring** | Evaluates if retrieved content is sufficient |
| **Gap marking** | Flags unanswerable queries for later review |
| **Self-reflection** | Critiques own retrieval, iterates if needed |

### Why It Works

| Problem | How Agentic RAG Helps |
|---------|----------------------|
| Bad queries | Subagent refines before searching |
| Complex questions | Decomposition handles multi-hop |
| Hallucination | Confidence check prevents uncertain answers |
| No learning | Gap log captures failures for improvement |

### Considerations

- Latency overhead (multiple LLM calls)
- Prompt engineering complexity
- Need clear handoff protocol with main agent

---

## How They Work Together

```mermaid
flowchart LR
    subgraph Ingestion
        A[Raw Docs] --> B[Synthetic Docs]
        A --> C[Knowledge Schema]
    end

    subgraph Query
        D[User Query] --> E[Agentic RAG]
        C --> E
        B --> E
        E --> F[Answer + Confidence]
    end
```

| Phase | What It Addresses |
|-------|-------------------|
| **Preprocessing** | Source quality, context preservation, retrieval accuracy |
| **Runtime** | Query quality, multi-hop, confidence, gap detection |

The preprocessing techniques create a richer search surface. The agentic layer uses that surface intelligently.
