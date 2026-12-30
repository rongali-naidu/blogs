---
title: "From Text to Answer: How RAG Really Works Under the Hood"
date: 2026-12-30
tags: [genai, rag, aws]
publish: true
---

# From Text to Answer: How RAG Really Works Under the Hood

*Embeddings, vector stores, GraphRAG and the LLM loop, explained with one running example (AIP-C01 study notes).*

## The running example

A bank customer asks: **"Why did my bank take $35?"**

The answer is in a policy document: *"Overdraft fees are $35 per transaction."*

The only thing the two share is **"$35"**. The customer never says "overdraft" or "fee", yet a RAG (Retrieval-Augmented Generation) system finds the right passage. This post explains how, step by step.

## 1. Embeddings: turning meaning into numbers

An **embedding** is a list of numbers (e.g. 1,024 of them) that represents what a piece of text *means*. For a gentler introduction, see [Embeddings: The Foundation of RAG](what_are_embeddings.md).

The numbers look random, but they aren't. A toy version with three readable dimensions:

| Text | money? | complaint? | travel? |
|---|---|---|---|
| "I was charged an overdraft fee" | 0.9 | 0.7 | 0.0 |
| "Why did my bank take $35?" | 0.8 | 0.6 | 0.0 |
| "Book me a flight to Paris" | 0.1 | 0.0 | 0.9 |

The first two have almost identical numbers despite sharing no words. **Closeness of numbers = closeness of meaning.** Real models use hundreds or thousands of dimensions that humans can't read individually, but the principle is the same.

### How a vector is generated

When you call a text embedding model such as **Amazon Titan Text Embeddings V2**, this is what typically happens inside:

1. **Tokenize:** the text is split into sub-word pieces, and each piece gets an ID.
2. **Embedding lookup:** each token ID becomes a starting vector, taken from a learned table.
3. **Transformer layers (attention):** every token looks at every other token and adjusts its vector. "bank" next to "$35" shifts toward *money*, away from *river*.
4. **Pool:** the token vectors are combined, often by averaging, into **one vector for the whole text**.
5. **Normalize:** the vector is scaled to length 1, so comparisons use direction (meaning) only.

There is no random sampling step: the same text and the same model give the same vector, for all practical purposes.

### Why we can trust them

- **Training made it so.** The model was trained on huge numbers of text pairs. Paraphrases and question–answer pairs were *pulled together*, and unrelated text was *pushed apart*. Its whole job is "distance = difference in meaning".
- **It's benchmarked.** Public leaderboards (e.g. MTEB) compare embedding models on retrieval tasks.
- **Verify on your own data.** Build a golden set of questions with known correct chunks, then measure **recall@k** or use **Bedrock Knowledge Base evaluation** (context relevance, context coverage). See also [Evaluating RAG and Agent Systems](rag_and_agent_evaluation_criteria.md).

Similarity is usually measured with **cosine similarity**: close to 1.0 means very similar meaning, around 0 means unrelated.

## 2. One chunk = one vector

Documents are split into **chunks** (e.g. 300 tokens), and in standard RAG **each chunk gets exactly one vector**.

Per-token vectors exist only temporarily *inside* the model. They are pooled into one vector and then thrown away. Storing one vector per token would mean about 300 times as many vectors to store and search, and a single token's vector ("the", "are") carries little meaning on its own.

**Chunk size is a trade-off:**

| Chunk | Effect |
|---|---|
| Too big | The vector becomes a blurry average of many topics → weak matches |
| Too small | Sharp vector, but the LLM gets fragments without context |
| Balanced + overlap | The usual default |

**Smarter chunking:**

- **Hierarchical:** search the small *child* chunks (precise), return the bigger *parent* (context).
- **Semantic:** split where the topic changes, so each vector stays focused.

Embedding models also have an input limit (Titan V2: 8,192 tokens), which is one more reason to chunk.

## 3. What a vector store actually stores

Each **record** = one chunk:

```text
record ID  881
vector     [0.12, -0.03, ...]                        <- searched
text       "Overdraft fees are $35 per transaction." <- returned
metadata   { doc: "fees-2026.pdf", year: 2026 }      <- filtered
```

Bedrock Knowledge Bases store all three: the vector, the chunk text (default field name `AMAZON_BEDROCK_TEXT_CHUNK`) and the metadata.

### Two meanings of "index"

- **An OpenSearch index:** a collection of records, like a database table.
- **A vector index (HNSW, IVF):** a *search shortcut* built over the vectors so you don't compare against every one.

### How HNSW works internally

HNSW (Hierarchical Navigable Small World) stores, for each record ID, a short list of its **near-neighbour IDs**, arranged in layers. The top layers have a few long-jump "highway" links; the bottom layer has every vector with short local links.

```text
Layer 2:  881 ----------------------- 640              (few nodes, long jumps)
Layer 1:  881 ------ 97 ------ 412 -- 640
Layer 0:  every vector, linked to its close neighbours
```

A search starts at the top, hops to whichever neighbour is closer to the query, drops a layer when no neighbour is closer, and repeats until it reaches the closest vectors it can find. It is an **approximate** search: it trades a little accuracy for a lot of speed.

### The key insight: vectors are signposts, not storage

**A vector is not a compressed copy of the text.** Nothing in the RAG pipeline turns it back into words. The search returns **record IDs**, and the store then fetches the **stored text** for those IDs:

```text
query vector -> HNSW finds IDs [881, 412, 97]
             -> fetch text for those IDs
             -> return passages
```

Semantic search is **linking a question to stored text through vector closeness**.

> **Security note:** that doesn't make vectors anonymous. Researchers have shown that approximate text can sometimes be reconstructed from embeddings, so protect a vector store as carefully as the documents behind it.

## 4. When meaning isn't enough: hybrid search

Embeddings capture meaning, not exact strings. They are weak on:

- error codes ("ERR-4471")
- SKUs and account numbers
- rare names

**Hybrid search** combines vector (semantic) search with **keyword** search (typically BM25) and merges the results.

In Bedrock Knowledge Bases, set `overrideSearchType: "HYBRID"`. It depends on the vector store:

| Vector store | Hybrid search? |
|---|---|
| OpenSearch (Serverless and Managed) | Yes |
| Aurora PostgreSQL | Yes (needs a filterable text field) |
| MongoDB Atlas | Yes (needs a text search index as well as the vector index) |
| S3 Vectors, Pinecone | No, semantic only |

Support has grown over time and varies by Region, so check the current AWS documentation before you choose a store.

## 5. GraphRAG: from *similar* to *connected*

Vector search finds text that is **similar** to the question. Some questions need facts that are **connected** across documents, so here we switch to a medical example:

> "Which trials gave metformin to patients also taking warfarin?"

One document says metformin was tested in Trial 017. Another says Trial 017's patients were on warfarin. Neither chunk alone answers the question, and the second never mentions metformin at all.

### Ingestion: entities are extracted once, up front

When the Knowledge Base syncs:

1. Documents are chunked and embedded, as usual.
2. **An LLM reads the chunks** and extracts entities and relationships.
3. Everything goes into **Amazon Neptune Analytics** as a graph. Simplified, it looks like this:

```text
(:Chunk {text, embedding})  -PART_OF->    (:Document)
(:Chunk)                    -MENTIONS->   (:Entity {name, type})
(:Entity)                   -TESTED_IN->  (:Entity)
```

**Entity nodes are shared.** "Trial 017" is *one* node, even when ten documents mention it. That shared node is the bridge between documents.

This is why GraphRAG **ingestion is slower and costs more**: an LLM has to process every chunk. Queries avoid that cost because they only follow stored links.

### Query: vectors find the entry point, the graph expands

```text
Query      --vector search-->  chunk-310  (about metformin)
chunk-310  --MENTIONS-->       Trial 017
Trial 017  <--MENTIONS--       chunk-2045 (other doc: "...on warfarin")
Both chunks go to the LLM -> "Trial 017"
```

**Why start with vectors when the question already names "metformin"?**

- Names don't match exactly: the user says "the diabetes pill", the documents say "Glucophage" or "metformin HCl".
- Many questions name no entity at all.
- The vector search also retrieves the **evidence chunks** that the graph then expands from.

### HNSW vs a knowledge graph: both "graphs", different jobs

| | HNSW | GraphRAG knowledge graph |
|---|---|---|
| Nodes | Vectors (chunks) | Real-world entities (and the chunks that mention them) |
| Edges mean | "Numerically close" | Real relationships ("treats", "tested in") |
| Built by | A math algorithm | An LLM reading the documents |
| Purpose | **Speed** | **Multi-hop reasoning** |

For more on building the graph itself, see [Ontology to Knowledge Graphs](ontology_to_knowledge_graphs.md).

## 6. The LLM is a separate model

The embedding model and the LLM are **two different models with different vector spaces**. Your stored vectors never reach the LLM. The handoff is **plain text**:

```text
Question --Titan Embeddings--> vector --search--> IDs --> chunk TEXT
Question + chunk TEXT --> Claude/Nova --> answer
```

Consequences:

- You can **swap the LLM** without re-embedding anything.
- **Changing the embedding model means re-embedding everything**, because old and new vectors aren't comparable. In Bedrock Knowledge Bases, that means a new Knowledge Base.
- Queries and documents **must use the same embedding model**.

### Inside the LLM: the same start, a different finish

The LLM also tokenizes, looks up its *own* token embeddings, and runs transformer layers. Two things differ:

- Each token can only see itself and the tokens **before** it.
- Instead of pooling everything into one vector, it predicts **the next token**, then repeats.

```text
prompt -> layers -> probability for every token -> pick one -> append -> repeat
```

The **inference parameters** act on this loop:

- **temperature:** low = focused and repeatable; high = varied.
- **top_p / top_k:** limit which candidate tokens can be picked.
- **max_tokens / stop sequences:** help decide when the loop ends. In the Bedrock Converse API, `stopReason` tells you why it did, e.g. `end_turn`, `stop_sequence` or `max_tokens`.

The loop also explains why:

- **output tokens are slower and cost more** than input tokens (roughly one loop per output token);
- **streaming** works (`ConverseStream` sends the text as it's generated);
- **shorter answers** cut both latency and cost.

For a full walk-through of the "pick one" step, see [How LLMs Pick the Next Word](how_llm_picks_next_word.md).

## 7. The whole picture

```text
INGESTION
documents -> chunk -> embedding model -> one vector per chunk
          -> store {ID, vector, text, metadata} + HNSW index
          -> (GraphRAG) LLM extracts entities -> Neptune graph

QUERY
question -> same embedding model -> vector
         -> HNSW (+ keyword search if hybrid) -> record IDs -> chunk text
         -> (GraphRAG) follow entity links -> more chunks
         -> prompt = question + chunks -> LLM generation loop -> answer
```

## Exam cheat sheet

| If the question says... | Think... |
|---|---|
| "Find semantically similar content" | Embeddings + vector search (HNSW / ANN) |
| "Exact codes, IDs, product numbers" | **Hybrid search** (vector + keyword) |
| "Relationships across documents", "multi-hop" | **GraphRAG** (Bedrock KB + Neptune Analytics) |
| "Precise retrieval but full context" | **Hierarchical chunking** |
| "Retrieval returns irrelevant or blurry matches" | Chunk size / semantic chunking / reranker |
| "Changed the embedding model" | **Re-embed everything** |
| "Swap Claude for Nova" | No re-embedding needed |
| "Make output more deterministic" | Low **temperature** (more repeatable, not a strict guarantee) |
| "Stop output at a marker" | **Stop sequence** |
| "Measure retrieval quality" | Golden set, recall@k, Bedrock KB evaluation |
| "GraphRAG ingestion slow or costly" | LLM entity extraction on every chunk |

**The one sentence to remember:** *Embeddings turn meaning into position; vector search links questions to stored text by position; graphs link facts by relationship; the LLM only ever sees text.*
