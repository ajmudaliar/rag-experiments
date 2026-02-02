# Research References

Papers and resources that inform the approaches in this project.

---

## Synthetic Document Generation & Contextual Chunking

### Anthropic's Contextual Retrieval (2024)
**Link:** [anthropic.com/news/contextual-retrieval](https://www.anthropic.com/news/contextual-retrieval)

Prepends chunk-specific context to each chunk before embedding. Instead of embedding "SSO uses SAML 2.0", embed "This chunk is from the Enterprise Plan documentation. SSO uses SAML 2.0."

**Key finding:** Reduces retrieval failure by up to 67%.

**Relevance:** Validates the synthetic document approach—enriching chunks with context before embedding.

---

### RAPTOR (2024)
**Paper:** [arxiv.org/abs/2401.18059](https://arxiv.org/abs/2401.18059)

Recursively clusters and summarizes chunks into a hierarchical tree. Retrieval can happen at different abstraction levels.

```
Level 3: [High-level summary]
         /              \
Level 2: [Summary A]    [Summary B]
         /    \          /    \
Level 1: [Chunk] [Chunk] [Chunk] [Chunk]
```

**Key insight:** Different queries need different granularity. Some need specific details, others need overview.

**Relevance:** Supports multi-level retrieval in the knowledge schema approach.

---

## Knowledge Graphs for RAG

### GraphRAG (2025)
**Paper:** [arxiv.org/abs/2501.00309](https://arxiv.org/abs/2501.00309)

Uses graph structures to encode relationships between entities. Enables multi-hop reasoning by traversing edges.

**Key insight:** Flat vector search can't follow relationships. "Who is the CEO of the company that acquired X?" requires graph traversal.

**Relevance:** Motivates the knowledge schema/graph approach.

---

### KG²RAG (NAACL 2025)
**Paper:** [aclanthology.org/2025.naacl-long.449](https://aclanthology.org/2025.naacl-long.449/)

Uses knowledge graphs for fact-level relationships between chunks. Shows improved diversity and coherence in retrieved results.

**Relevance:** Demonstrates value of explicit entity/relationship extraction.

---

### KG-RAG (Nature 2025)
**Paper:** [nature.com/articles/s41598-025-21222-z](https://www.nature.com/articles/s41598-025-21222-z)

Dual-channel retrieval combining dense passage retrieval with graph neural networks. Structured semantic paths alongside vector similarity.

**Relevance:** Hybrid approach—use both vector search and graph traversal.

---

## Agentic RAG & Self-Knowledge

### Agentic RAG Survey (2025)
**Paper:** [arxiv.org/abs/2501.09136](https://arxiv.org/abs/2501.09136)

Comprehensive taxonomy of agentic RAG systems:
- **Single-agent:** One LLM with retrieval tools
- **Multi-agent:** Specialized agents for different tasks
- **Hierarchical:** Orchestrator + worker agents

Covers reflection, planning, and tool use patterns.

**Relevance:** Framework for designing the agentic RAG subagent.

---

### Self-RAG (2023)
**Paper:** [arxiv.org/abs/2310.11511](https://arxiv.org/abs/2310.11511)

LLM learns to retrieve on-demand and self-critique using reflection tokens:
- `[Retrieve]` — Should I retrieve?
- `[IsRel]` — Is this relevant?
- `[IsSup]` — Is this supported?
- `[IsUse]` — Is this useful?

**Key insight:** The model can learn when retrieval helps and when it doesn't.

**Relevance:** Informs confidence assessment in agentic RAG.

---

### SKILL-RAG (2025)
**Paper:** [arxiv.org/abs/2509.20377](https://arxiv.org/abs/2509.20377)

Uses reinforcement learning to elicit self-knowledge. Model learns what it knows vs. what it needs to retrieve.

**Key insight:** Don't retrieve for everything—only when the model's parametric knowledge is insufficient.

**Relevance:** Supports selective retrieval in agentic approach.

---

## Gap Detection

### GapView (2025)
**Paper:** [openreview.net/forum?id=yE9lzNc07m](https://openreview.net/forum?id=yE9lzNc07m)

Framework for detecting knowledge gaps in RAG pipelines with coverage visualization.

**Key insight:** Systematically identify what queries can't be answered.

**Relevance:** Directly relevant to gap detection in agentic RAG.

---

## Industry Implementations

### Azure Agentic Retrieval
**Docs:** [learn.microsoft.com/azure/search/agentic-retrieval-overview](https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-overview)

Production agentic retrieval system:
- Query decomposition
- Multi-query parallel execution
- Result aggregation

**Relevance:** Real-world architecture reference.

---

## Key Takeaways

| Paper | Key Contribution | Applied In |
|-------|------------------|------------|
| Contextual Retrieval | Chunk enrichment | Synthetic docs |
| RAPTOR | Hierarchical retrieval | Knowledge schema |
| GraphRAG | Multi-hop reasoning | Knowledge graph |
| Self-RAG | Reflection tokens | Agentic RAG |
| Agentic RAG Survey | Architecture patterns | Subagent design |
| GapView | Coverage analysis | Gap detection |
