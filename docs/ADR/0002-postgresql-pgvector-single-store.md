# ADR-0002: PostgreSQL + pgvector as the single data and vector store

| Field | Value |
|---|---|
| Status | **Accepted**; index choice amended by [ADR-0006](0006-jdbc-exact-vector-search.md) |
| Date | 2026-12-09 |
| Deciders | ChamathDilshanC |
| Implementation | Implemented in `quizora-backend` |

## Context

Quizora AI stores relational data (documents, quizzes, questions, attempts) and vector embeddings of document chunks for similarity search. Questions must reference the chunks they were generated from, and ingest must replace a document's chunks atomically.

## Decision

Store both relational data and embeddings in one PostgreSQL database with the pgvector extension. `chunks.embedding` is a `vector(N)` column. Searches use cosine distance and are always filtered by `document_id`. (The HNSW index proposed here originally was not adopted; see ADR-0006.)

## Alternatives considered

| Alternative | Trade-off |
|---|---|
| Dedicated vector database (Pinecone, Qdrant, Weaviate) | Strong vector features, but a second data store, no transactions with app data, extra cost and operations. |
| OpenSearch / Elasticsearch k-NN | Good hybrid search, but heavy to run and costly for the free tier. |
| Spring AI `PgVectorStore` default table | Less code, but its own table layout; a custom `chunks` table keeps foreign keys to `documents` and `questions` (Open Question OQ-5). |

## Consequences

- One database to back up, migrate, and secure; foreign keys and transactions span app data and vectors.
- Embedding dimension is fixed per column; changing models requires a migration and re-embedding.
- Vector search load shares resources with transactional queries; acceptable at MVP scale and revisited if search latency grows.
- Requires a PostgreSQL host with pgvector (Docker image, RDS, Neon, or Supabase all support it).
