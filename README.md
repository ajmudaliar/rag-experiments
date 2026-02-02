# RAG Experiments

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](https://www.python.org)

Exploring advanced retrieval-augmented generation (RAG) techniques beyond basic vector search.

## Why This Exists

Basic RAG (embed → retrieve → generate) works for simple cases, but has fundamental limitations:

| Limitation | Impact |
|------------|--------|
| **Query-dependent** | Poor or ambiguous queries yield poor results |
| **No knowledge awareness** | System doesn't know what it knows |
| **No gap detection** | Can't identify what's missing from the knowledge base |
| **Single-hop retrieval** | Struggles with complex, multi-part questions |
| **Context loss** | Chunks lose meaning when separated from source |

This repo explores three approaches to address these limitations.

## Approaches

```mermaid
flowchart LR
    subgraph Preprocessing
        A[Synthetic Document Generation]
        B[Knowledge Schema / Graph]
    end

    subgraph Runtime
        C[Agentic RAG]
    end

    A --> C
    B --> C
```

### 1. Synthetic Document Generation

Transform raw documents into structured Q&A pairs during ingestion. Instead of searching raw text, search against pre-generated questions that the content can answer.

**Benefits:**
- Aligns query semantics with stored content
- Explicit visibility into extracted knowledge
- Acts as a quality filter

### 2. Knowledge Schema / Graph

Create a structured index of what knowledge exists—topics, entities, coverage—with links back to source chunks.

**Benefits:**
- Multi-level retrieval (schema → synthetic docs → raw)
- Enables clarifying questions
- Reveals knowledge gaps

### 3. Agentic RAG

Replace direct retrieval with a reasoning subagent that can refine queries, decompose complex questions, assess confidence, and flag gaps.

**Benefits:**
- Compensates for poor user queries
- Knows when it doesn't know
- Generates learning signals from failures

## Project Structure

```
rag-experiments/
├── docs/                       # Detailed documentation
│   ├── 01-problem.md          # Why basic RAG falls short
│   ├── 02-approaches.md       # Deep dive into each approach
│   ├── 03-research.md         # Papers & references
│   └── 04-experiment-log.md   # What we tried, results
│
├── src/                       # Python implementations
│   ├── baseline/              # Basic RAG for comparison
│   ├── synthetic_docs/        # Approach 1
│   ├── knowledge_graph/       # Approach 2
│   └── agentic_rag/           # Approach 3
│
├── notebooks/                 # Exploration & demos
├── data/                      # Sample documents
└── pyproject.toml
```

## Setup

```bash
# Clone
git clone https://github.com/ajmudaliar/rag-experiments.git
cd rag-experiments

# Install dependencies
pip install -e .

# Run experiments
python -m src.baseline.run
```

## Research References

This work builds on:

- [Anthropic's Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval) — Chunk-specific context prepending
- [RAPTOR](https://arxiv.org/abs/2401.18059) — Hierarchical summarization trees
- [GraphRAG](https://arxiv.org/abs/2501.00309) — Graph structures for multi-hop reasoning
- [Self-RAG](https://arxiv.org/abs/2310.11511) — On-demand retrieval with self-critique
- [Agentic RAG Survey](https://arxiv.org/abs/2501.09136) — Taxonomy of agentic architectures

## Status

🚧 **Work in Progress**

- [ ] Baseline RAG implementation
- [ ] Synthetic document generation
- [ ] Knowledge schema extraction
- [ ] Agentic RAG subagent
- [ ] Evaluation framework
- [ ] Comparison results

## License

MIT
