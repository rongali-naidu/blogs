---
title: "Vector Databases Through Relational Eyes"
date: 2026-12-30
tags: [genai, vector-database, sql, aws]
publish: true
---

# Vector Databases Through Relational Eyes

*If you know tables, rows and indexes, you already know most of a vector database. A companion to [How RAG Really Works Under the Hood](how_rag_works_under_the_hood.md).*

## The idea in one line

A vector database is a database where **one column holds embeddings**, with **a special index** that answers "which rows are *closest* to this?" instead of "which rows *equal* this?".

Everything else (tables, rows, keys, filters, replicas, partitions) is familiar.

## 1. The vocabulary map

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

HNSW answers *closeness* questions:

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

GraphRAG is essentially *adding join tables between chunks and entities*, so the system can follow relationships that vector closeness alone could miss. There is a worked example in [the RAG post](how_rag_works_under_the_hood.md#5-graphrag-from-similar-to-connected).

## 6. Scaling: you already know this part

- **Shards** are partitions: more data is split across nodes and searched in parallel.
- **Replicas** are read replicas: more queries per second, plus failover.
- **Quantization** is column compression: fp16 makes vectors 2× smaller, byte 4×, binary 32×. Smaller vectors need less RAM, at some cost in accuracy.
- **An index per domain**, with a router in front, is like a schema per business unit: smaller indexes and separate permissions.

## 7. Hybrid search = two indexes, one query

A relational table can have **both** a B-tree and a full-text index. Hybrid search is the same idea, with a full-text index and a vector index over the same rows:

```text
inverted index (BM25) -> "ERR-4471" exact term match
HNSW (k-NN)           -> "card stopped working" meaning
                      -> normalize + merge scores -> top k
```

**OpenSearch** is a natural fit because it started as a keyword search engine and added vectors later, so both live in one engine. PostgreSQL can do it too, by combining its full-text search with pgvector. For when you need hybrid search, and which Bedrock vector stores support it, see [the RAG post](how_rag_works_under_the_hood.md#4-when-meaning-isn-t-enough-hybrid-search).

## 8. Where the analogy breaks

| Relational intuition | Vector reality |
|---|---|
| Queries return only rows that match | There's always a "nearest" row, even if it's irrelevant. Use score thresholds or rerankers |
| Changing a column type = `ALTER TABLE` | Changing the **embedding model** = **re-embed every row**; old and new vectors can't be compared |
| Foreign keys stop orphan rows | OpenSearch enforces none. Delete a source document without cleaning up, and its **old chunks can still feed answers** |
| A committed row is visible right away | True in pgvector. In OpenSearch, a new document is searchable only **after the next index refresh** |
| Updates and deletes are routine | Heavy updates and deletes wear down an HNSW index, so plan for merges, vacuuming or rebuilds |
| The column's meaning is obvious | The 1,024 numbers aren't human-readable; you **evaluate** with golden sets and recall@k |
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

If you want to load data into one, [Why Mastering Vector Databases is Important for Data Engineers](vectordb_for_data_engineers.md) covers ways to ingest into OpenSearch.

**One sentence to remember:** *A vector database is a normal table with one extra column and one extra index; the index finds rows by closeness, and the row's text is what the LLM reads.*
