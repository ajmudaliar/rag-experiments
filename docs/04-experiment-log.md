# Experiment Log

Tracking experiments, results, and learnings.

---

## Experiment Template

```markdown
## Experiment [N]: [Name]

**Date:** YYYY-MM-DD
**Hypothesis:** What do you expect to happen?

### Setup
- **Data:** What documents/dataset?
- **Approach:** What technique?
- **Models:** Embedding model, LLM, etc.
- **Config:** Key parameters

### Results
| Metric | Baseline | Experiment | Delta |
|--------|----------|------------|-------|
| Retrieval Precision@5 | | | |
| Answer Accuracy | | | |
| Latency (p50) | | | |

### Observations
- What happened?
- Surprises?

### Learnings
- What did you learn?
- What to try next?
```

---

## Experiments

### Experiment 0: Baseline RAG

**Date:** TBD
**Hypothesis:** Establish baseline performance with basic RAG.

**Setup:**
- **Data:** Sample documentation corpus
- **Approach:** Basic embed → retrieve → generate
- **Models:**
  - Embedding: `text-embedding-3-small`
  - LLM: `gpt-4o-mini`
- **Config:** Chunk size 500, top-k 5

**Results:** TBD

---

### Experiment 1: Synthetic Q&A Generation

**Date:** TBD
**Hypothesis:** Generating Q&A pairs from chunks will improve retrieval precision.

**Setup:**
- **Data:** Same corpus as baseline
- **Approach:** LLM generates questions each chunk can answer
- **Models:**
  - Generation: `gpt-4o-mini`
  - Embedding: `text-embedding-3-small`
- **Config:** 3-5 questions per chunk

**Results:** TBD

---

### Experiment 2: Knowledge Schema

**Date:** TBD
**Hypothesis:** A topic/entity index enables more targeted retrieval.

**Setup:** TBD

**Results:** TBD

---

### Experiment 3: Agentic RAG

**Date:** TBD
**Hypothesis:** Query refinement and confidence scoring improve answer quality.

**Setup:** TBD

**Results:** TBD

---

## Comparison Matrix

| Approach | Retrieval Precision | Answer Accuracy | Latency | Gap Detection | Notes |
|----------|--------------------:|----------------:|--------:|:-------------:|-------|
| Baseline | - | - | - | ❌ | |
| + Synthetic Docs | - | - | - | ❌ | |
| + Knowledge Schema | - | - | - | ✅ | |
| + Agentic RAG | - | - | - | ✅ | |

---

## Evaluation Dataset

Need to create:
- [ ] 50 answerable questions with ground truth
- [ ] 20 unanswerable questions (for gap detection)
- [ ] 10 ambiguous questions (for query refinement)
- [ ] 10 multi-hop questions (for complex retrieval)
