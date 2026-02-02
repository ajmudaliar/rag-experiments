# The Problem with Basic RAG

## How Basic RAG Works

```mermaid
flowchart LR
    subgraph Ingestion
        A[Documents] --> B[Chunking]
        B --> C[Embedding]
        C --> D[(Vector Store)]
    end

    subgraph Retrieval
        E[User Query] --> F[Query Embedding]
        F --> G[Similarity Search]
        G --> H[Top-K Chunks]
        H --> I[LLM Generation]
        I --> J[Answer]
    end

    D --> G
```

This works. For simple, well-formed questions against clean documents, basic RAG delivers.

But it breaks down in real-world scenarios.

---

## Where Basic RAG Falls Short

### 1. Query Quality Dependency

Basic RAG assumes the user asks good questions. They don't.

| User Query | Problem |
|------------|---------|
| "How do I do the thing?" | Ambiguous - what thing? |
| "It's not working" | No context - what isn't working? |
| "Tell me about pricing" | Vague - which product? what aspect? |

**Result:** The retriever fetches irrelevant chunks, and the LLM hallucinates or gives generic answers.

### 2. No Knowledge Awareness

The system doesn't know what it knows.

- Can't tell the user "I have documentation on X, Y, Z—which are you asking about?"
- Can't proactively suggest related topics
- Can't identify when a question is unanswerable

### 3. Context Loss in Chunking

When you split a document into chunks:

```
Original: "Our enterprise plan includes SSO. SSO uses SAML 2.0..."

Chunk 1: "Our enterprise plan includes SSO."
Chunk 2: "SSO uses SAML 2.0..."
```

Chunk 2 loses the context that this is about the enterprise plan. The embedding captures "SSO" and "SAML" but not "enterprise plan."

### 4. Single-Hop Retrieval

Complex questions require multiple pieces of information:

> "What's the difference between the enterprise and pro plans for SSO?"

This needs:
1. Enterprise plan SSO features
2. Pro plan SSO features
3. A comparison

Basic retrieval might get one chunk but miss the others.

### 5. No Gap Detection

When the knowledge base can't answer a question, basic RAG either:
- Hallucinates an answer
- Says "I don't know" without insight

It doesn't capture:
- What questions are being asked that we can't answer
- What topics have coverage gaps
- Where users are getting stuck

---

## The Cost of These Failures

| Failure Mode | User Impact | Business Impact |
|--------------|-------------|-----------------|
| Wrong answer | Frustration, lost trust | Support tickets, churn |
| "I don't know" | Dead end | Missed opportunity to help |
| Irrelevant results | Wasted time | Poor product perception |
| No gap detection | Persistent problems | Can't improve |

---

## What We Need

A RAG system that:

1. **Handles bad queries** — Refines, clarifies, decomposes
2. **Knows what it knows** — Can navigate and suggest
3. **Preserves context** — Chunks carry their meaning
4. **Retrieves comprehensively** — Multi-hop when needed
5. **Detects gaps** — Learns from failures

The following approaches address these needs.
