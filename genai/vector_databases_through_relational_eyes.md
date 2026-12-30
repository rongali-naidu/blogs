---
title: "Vector Databases Through Relational Eyes"
date: 2026-12-30
tags: [genai, vector-database, sql, aws]
publish: true
---

# Vector Databases Through Relational Eyes

*If you know tables, rows and indexes, you already know most of a vector database.*

AI applications have made vector databases a common part of the data stack, and their vocabulary can make them look like something entirely new. They mostly aren't. This post explains what vectors are and why they matter, then maps each vector database concept to its relational equivalent, and finishes with the places where the comparison breaks down.

## First, the essentials

### Why do we need vectors at all?

A regular database is great at finding values that **match**. It struggles when the *meaning* matches but the words don't.

A bank customer asks: *"Why did my bank take money from my account?"* The answer sits in a row that says: *"Overdraft fees are $35 per transaction."* A search like `WHERE chunk_text LIKE '%take money%'` finds nothing.

**Vectors** solve this. An **embedding model** (a machine learning model, such as Amazon Titan Text Embeddings) reads a piece of text and returns a fixed-length list of numbers, called a **vector** or **embedding**. The model is trained so that texts with similar meaning get similar numbers.

Here is a toy version with three made-up dimensions:

| Text | money? | complaint? | travel? |
|---|---|---|---|
| "Why did my bank take money from my account?" | 0.8 | 0.6 | 0.0 |
| "Overdraft fees are $35 per transaction." | 0.9 | 0.4 | 0.0 |
| "Book me a flight to Paris" | 0.1 | 0.0 | 0.9 |

The first two rows are close together, and the third is far away. Real embeddings have hundreds or thousands of dimensions, and no single number has a readable label, but the idea is the same: **"similar meaning" becomes "small distance", and distance is something a database can calculate.**

### What do people use this for?

Searching by meaning is called **semantic search**. Its best-known use today is **RAG (Retrieval-Augmented Generation)**, which lets a large language model (LLM) answer questions from your own documents:

1. **Load:** split documents into small passages called **chunks**, create an embedding for each one, and store both.
2. **Search:** turn the user's question into an embedding, and find the chunks closest to it.
3. **Answer:** give those chunks to the LLM along with the question.

The vector database handles the storing and searching. This post uses that banking example throughout.

### The tools in this post

- **pgvector** is an open-source PostgreSQL extension. It adds a vector column type and vector indexes to a database you may already run.
- **OpenSearch** is an open-source search and analytics engine, built on the Apache Lucene search library. It began in 2021 as a fork of Elasticsearch. It stores data as JSON documents and is widely used for text search and log analytics. It can also index vectors, so it works as a vector database too. AWS offers it as a managed service (**Amazon OpenSearch Service**), including a serverless option.
- **Amazon Bedrock Knowledge Bases** is a managed AWS service that runs the RAG steps for you, on top of a vector store such as OpenSearch or Aurora PostgreSQL.

## The idea in one line

A vector database is a database where **one column holds embeddings**, with **a special index** that answers "which rows are *closest* to this?" instead of "which rows *equal* this?".

Everything else (tables, rows, keys, filters, replicas, partitions) is familiar.

![Side-by-side comparison. Storage: a relational table splits facts into typed columns (id, fee_type, amount, year), while a vector table keeps the whole chunk_text plus an embedding column of numbers. Lookup: the relational database follows a B-tree of sorted keys straight to row 412; the vector database hops through near neighbours to the rows closest to the question, returning 881, 97 and 412, nearest first. Vector results are approximate, and close does not always mean relevant, so use a score cutoff. Familiar terms are then paired: row and chunk, primary key and record ID, WHERE clause and metadata filter, full table scan and flat brute-force search, full-text index and BM25 keyword ranking, schema migration and re-embedding everything with a new AI model. The core idea is one extra column plus one extra index, though production systems also differ in filtering, compression, hybrid ranking and tenant isolation.](../images/vector-vs-relational.png)

## 1. The vocabulary map

Keep this table as a reference. The terms that are new here, such as HNSW and k-NN, are explained in the sections that follow.

| Relational database | Vector database (OpenSearch / pgvector) |
|---|---|
| Database | Domain / cluster / collection (OpenSearch Serverless) |
| **Table** | **Index** (OpenSearch) / table (pgvector) |
| **Row** | **Record / document**: one chunk |
| **Primary key** | **Record ID** (`_id`) |
| `TEXT` column | `text` field: the **chunk text** |
| Indexed lookup columns | `keyword` / `date` / `integer` **metadata** fields |
| *(no equivalent)* | **`knn_vector` field / `VECTOR` column: the embedding** |
| **Foreign key** | `doc_id` / `source_uri` metadata → the source document (not enforced in OpenSearch) |
| Schema / DDL | **Mapping** (OpenSearch) / `CREATE TABLE` (pgvector) |
| **B-tree index** | **HNSW / IVF index** |
| `WHERE` clause | **Metadata filter** |
| `ORDER BY … LIMIT k` | **k-NN query** (`k` nearest) |
| Full table scan | **Exact (brute-force) k-NN** |
| Full-text index | Inverted index + **BM25** |
| Schema migration | **Re-embedding** (new embedding model = new vectors) |

## 2. The table, in SQL terms

Here is a vector table in **pgvector** (e.g. on Aurora PostgreSQL). Seeing it in SQL makes the mapping obvious.

```sql
CREATE EXTENSION vector;

CREATE TABLE bank_chunks (
    id         BIGINT PRIMARY KEY,   -- record ID
    doc_id     TEXT,                 -- "foreign key" to source document
    chunk_text TEXT,                 -- what the LLM will read
    domain     TEXT,                 -- metadata
    published  DATE,                 -- metadata
    embedding  VECTOR(1024)          -- the new column type
);
```

| id | doc_id | chunk_text | domain | published | embedding |
|---|---|---|---|---|---|
| 881 | fees-2026.pdf | "Overdraft fees are $35…" | retail-banking | 2026-03-01 | [0.12, -0.03, …] |
| 412 | fees-2026.pdf | "Platinum accounts waive…" | retail-banking | 2026-03-01 | [0.10, -0.01, …] |
| 97 | fees-2023.pdf | "Overdraft fees are $30…" | retail-banking | 2023-01-15 | [0.15, 0.02, …] |

**The same record in OpenSearch** is a JSON document, with `881` as its `_id`:

```text
{
  "doc_id": "fees-2026.pdf",
  "chunk_text": "Overdraft fees are $35…",
  "domain": "retail-banking",
  "published": "2026-03-01",
  "embedding": [0.12, -0.03, ...]
}
```

**In Bedrock Knowledge Bases**, most of this is set up for you: a vector field, a text field (`AMAZON_BEDROCK_TEXT_CHUNK` by default) and a metadata field (`AMAZON_BEDROCK_METADATA` by default). If you bring your own vector store, you map your own field names, and you can add custom metadata to filter on.

## 3. The index: B-tree vs HNSW

A B-tree answers *equality and range* questions:

```sql
CREATE INDEX idx_published ON bank_chunks (published);

SELECT * FROM bank_chunks
WHERE  published > '2025-01-01';     -- exact, fast
```

A sorted tree can't help with "closest", because a list of 1,024 numbers has no useful sort order. Vector databases use other structures instead:

- **HNSW (Hierarchical Navigable Small World)** links each vector to its near neighbours, forming a graph. A search starts with a few long jumps, like taking a highway, then follows shorter local links until it can't get any closer.
- **IVF (Inverted File)** groups vectors into clusters, and searches only the clusters nearest to the question.

To see how these work in detail, follow the links in [Further reading](#further-reading). HNSW is the more common choice, and it answers *closeness* questions:

```sql
CREATE INDEX idx_embedding ON bank_chunks
USING hnsw (embedding vector_cosine_ops)
WITH (m = 16, ef_construction = 128);
```

| | B-tree | HNSW / IVF |
|---|---|---|
| Question | "= 881", "> 2025-01-01" | "nearest to this vector" |
| Structure | Sorted tree of values | Layered neighbour graph (HNSW) / clusters (IVF) |
| Answer | **Exact** | **Approximate**: may miss a true neighbour |
| Without the index | Full table scan | Brute-force distance to every vector |
| Tuning | Rarely | HNSW: `m`, `ef_construction` (build); `ef_search` (query) |
| Memory | Works well partly cached | Fast only when it **mostly fits in RAM** |

How memory is used depends on the engine. pgvector stores its index on disk like any other PostgreSQL index and relies on caching. OpenSearch normally loads the graph into memory, but also offers a disk-based mode that uses less RAM in exchange for higher latency.

**The one real difference:** a vector index **trades a little accuracy for a lot of speed**. A B-tree never does.

## 4. The query: `ORDER BY distance LIMIT k`

Finding the *k* closest vectors is called a **k-NN (k-nearest neighbours)** query. Closeness is often measured with **cosine distance**, which compares the direction of two vectors: 0 means they point the same way, and larger values mean they are less alike.

Semantic search, written as SQL:

```sql
SELECT id, chunk_text, doc_id
FROM   bank_chunks
WHERE  domain = 'retail-banking'         -- metadata filter
  AND  published > '2025-01-01'
ORDER  BY embedding <=> :query_vector    -- cosine distance
LIMIT  5;                                -- k = 5
```

The same query in OpenSearch:

```text
{
  "size": 5,
  "query": {
    "knn": {
      "embedding": {
        "vector": [0.11, -0.02, ...],
        "k": 5,
        "filter": {
          "bool": {
            "must": [
              { "term":  { "domain": "retail-banking" } },
              { "range": { "published": { "gt": "2025-01-01" } } }
            ]
          }
        }
      }
    }
  }
}
```

**What happens, step by step:**

1. **The question becomes a vector:** the app calls the *same* embedding model that was used at ingestion.
2. **The index finds the nearest records:** HNSW hops through its graph → `[881, 412]`.
3. **The rows are fetched:** the database reads `chunk_text` and `doc_id` for those records.
4. **The text goes back to the app**, which puts it into the LLM prompt.

> **Key insight:** the vector is only used to **find** the row. The row's **text** is what the LLM reads, just as a B-tree entry leads you to a row but isn't the row itself.

### Filter placement is a query-planner problem

| Strategy | Relational equivalent | Good to know |
|---|---|---|
| Filter **during** the k-NN search | Index + predicate together | Usually the best default |
| Filter **after** the k-NN search | Take the top rows, then apply `WHERE` | You can end up with fewer than *k* results |
| Filter **first**, then exact k-NN | `WHERE` narrows to a few rows, then a scan | Great when the filter is very selective |

**Watch out: the SQL query above can hit the second case.** When PostgreSQL uses the HNSW index, pgvector finds a limited set of nearest candidates (`hnsw.ef_search`, 40 by default) and *then* applies the `WHERE` clause. If most candidates are filtered out, you get fewer than 5 rows, even though more matching rows exist.

What to do about it:

- **Turn on iterative index scans**, which keep scanning until enough rows pass the filter. They arrived in pgvector 0.8 and are on by default from 1.0. Before 1.0, enable them yourself:

  ```sql
  SET hnsw.iterative_scan = strict_order;
  ```

- **Selective filter?** A plain B-tree index on the filter column lets PostgreSQL filter first and then compare exactly.
- **Only a few filter values?** Use a **partial** HNSW index per value. For many values, **partition** the table.

## 5. Joins → links

| Relational | Vector / RAG world |
|---|---|
| `JOIN documents ON chunks.doc_id = documents.id` | `doc_id` / source URI metadata → **citation** back to the source file |
| Parent–child tables | **Hierarchical chunking**: search the child row, return the parent row's text |
| Many-to-many link table | **GraphRAG**: `Chunk —MENTIONS→ Entity` edges in Neptune Analytics |
| Recursive CTE (multi-hop join) | **Graph traversal**: `Drug → Trial → Patient group` |

**GraphRAG** is worth a closer look. Suppose someone asks, *"Which trials gave metformin to patients also taking warfarin?"* One document says metformin was tested in Trial 017. Another says the patients in Trial 017 were on warfarin. Neither chunk answers the question alone, and the second never mentions metformin, so vector closeness may miss it.

GraphRAG uses an LLM to extract entities such as "Trial 017" from each chunk, then stores the links in a graph database such as Amazon Neptune Analytics. In relational terms, it *adds join tables between chunks and entities*, so a search can start from a close match and then follow the links.

## 6. Scaling: you already know this part

- **Shards** are partitions: more data is split across nodes and searched in parallel.
- **Replicas** are read replicas: more queries per second, plus failover.
- **Quantization** is column compression: fp16 makes vectors 2× smaller, byte 4×, binary 32×. Smaller vectors need less RAM, at some cost in accuracy.
- **An index per domain**, with a router in front, is like a schema per business unit: smaller indexes and separate permissions.

## 7. Hybrid search = two indexes, one query

Vectors capture meaning, but they are weak on exact strings such as error codes, product numbers and account numbers. Keyword search is the opposite. **Hybrid search** runs both and merges the results.

In relational terms, it's one table with a full-text index and a vector index over the same rows. The keyword side usually ranks results with **BM25**, a standard formula that scores a row higher when it contains the search terms, especially rare ones:

```text
inverted index (BM25) -> "ERR-4471" exact term match
HNSW (k-NN)           -> "card stopped working" meaning
                      -> normalize + merge scores -> top k
```

**OpenSearch** is a natural fit because it started as a keyword search engine and added vectors later, so both live in one engine. PostgreSQL can do it too, by combining its full-text search with pgvector.

## 8. Where the analogy breaks

| Relational intuition | Vector reality |
|---|---|
| Queries return only rows that match | There's always a "nearest" row, even if it's irrelevant. Use a minimum score, or a **reranker** (a second model that re-sorts the results by relevance) |
| Changing a column type = `ALTER TABLE` | Changing the **embedding model** = **re-embed every row**; old and new vectors can't be compared |
| Foreign keys stop orphan rows | OpenSearch enforces none. Delete a source document without cleaning up, and its **old chunks can still feed answers** |
| A committed row is visible right away | True in pgvector. In OpenSearch, a new document is searchable only **after the next index refresh** |
| Updates and deletes are routine | Heavy updates and deletes wear down an HNSW index, so plan for merges, vacuuming or rebuilds |
| The column's meaning is obvious | The 1,024 numbers aren't human-readable; you **evaluate** with test questions whose right answers you know, and measure how often the right chunk is in the top *k* (**recall@k**) |
| One correct answer | `ef_search` is a **speed vs recall dial** |

One more trap: unreadable doesn't mean anonymous. Approximate text can sometimes be reconstructed from embeddings, so give the vector column the same access controls as the text column.

## 9. Choosing a store, the DBA way

| Situation | Consider | Relational thinking |
|---|---|---|
| Already running PostgreSQL | **pgvector** | "Add a column and an index, not a new database" |
| Hybrid keyword + semantic search at scale | **OpenSearch** (Serverless or managed) | "Full-text + vector indexes on one table" |
| Huge, less frequently queried, cost-sensitive | **S3 Vectors** | "A low-cost storage tier you can still query directly" |
| Multi-hop relationships | **Neptune Analytics** (GraphRAG) | "Join tables + recursive queries" |
| Least effort end to end | **Bedrock Knowledge Bases** (on top of any of the above) | "Managed ETL + schema + query layer" |

## Quick recap

- **Record = row. Record ID = primary key. HNSW = index. Filter = `WHERE`. k-NN = `ORDER BY distance LIMIT k`.**
- **Shards** for data size, **replicas** for query volume, **quantization** for memory cost.
- **New embedding model** → re-embed everything, like a schema migration.
- **Exact codes or IDs** → add a full-text index (hybrid search).
- **Multi-hop questions** → add join tables between chunks and entities (GraphRAG).

**One sentence to remember:** *A vector database is a normal table with one extra column and one extra index; the index finds rows by closeness, and the row's text is what the LLM reads.*

## Further reading

**HNSW and IVF in depth**

- [Hierarchical navigable small world](https://en.wikipedia.org/wiki/Hierarchical_navigable_small_world) (Wikipedia): a short overview of HNSW.
- [A deep dive into IVFFlat and HNSW techniques](https://aws.amazon.com/blogs/database/optimize-generative-ai-applications-with-pgvector-indexing-a-deep-dive-into-ivfflat-and-hnsw-techniques) (AWS Database Blog): how both indexes work in pgvector, with a performance comparison. The best place to start for IVF.
- pgvector documentation for [HNSW](https://github.com/pgvector/pgvector#hnsw) and [IVFFlat](https://github.com/pgvector/pgvector#ivfflat): index options, query settings and tuning.
- [Indexing 1M vectors](https://github.com/facebookresearch/faiss/wiki/Indexing-1M-vectors) (Faiss wiki): benchmarks showing how speed and recall change with the HNSW and IVF settings.
- [Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs](https://arxiv.org/abs/1603.09320) (Malkov and Yashunin): the original HNSW paper.

**Related posts on this blog**

- [How RAG Really Works Under the Hood](how_rag_works_under_the_hood.md): the full journey from a question to an LLM's answer.
- [Why Mastering Vector Databases is Important for Data Engineers](vectordb_for_data_engineers.md): ways to load data into OpenSearch.
