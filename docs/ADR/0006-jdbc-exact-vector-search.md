# ADR-0006: JDBC persistence and exact vector search

| Field | Value |
|---|---|
| Status | **Accepted** |
| Date | 2026-12-09 |
| Deciders | ChamathDilshanC |
| Implementation | Implemented in `quizora-backend` |
| Amends | [ADR-0002](0002-postgresql-pgvector-single-store.md) (index choice only) |

## Context

The schema is small, queries are simple, and two need PostgreSQL features (`vector`, `jsonb`, `ON CONFLICT`). Every similarity search is restricted to a single document of at most a few hundred chunks. ADR-0002 proposed an HNSW index.

## Decision

- Use Spring `JdbcClient` with hand-written SQL; no JPA.
- Create **no** approximate vector index. Search with `WHERE document_id = ? ORDER BY embedding <=> ?`, using the B-tree index on `(document_id, chunk_index)` to restrict the rows.

## Alternatives considered

| Alternative | Trade-off |
|---|---|
| HNSW index | Filtering happens after the approximate search, so a search for one document among many can return too few or no rows; it also costs memory and write time. |
| JPA / Hibernate | Less SQL for simple cases, but custom types for vectors and more hidden behaviour. |

## Consequences

- Search is exact and its cost depends on one document's size, not on the total number of chunks.
- If cross-document search is added, revisit the index (HNSW with iterative scans, or partitioning).
- Row mapping is written by hand.
