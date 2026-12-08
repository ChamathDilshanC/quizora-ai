# ADR-0003: AWS SQS for asynchronous ingest and MCQ generation

| Field | Value |
|---|---|
| Status | **Accepted** |
| Date | 2026-12-09 |
| Deciders | ChamathDilshanC |
| Implementation | Implemented in `quizora-backend` and `quizora-infra` (infrastructure not applied) |

## Context

Text extraction, embedding, and LLM-based question generation can each take tens of seconds and fail intermittently because of external provider limits. Running them inside HTTP requests would cause timeouts, poor user experience, and lost work on failure.

## Decision

The API enqueues jobs on AWS SQS (`ingest-jobs`, `generate-jobs`), each with a dead-letter queue after 3 receives. A worker (the same Spring Boot artifact with `WORKER_ENABLED=true`) consumes them. Messages carry only entity IDs. Jobs are idempotent. Progress is written to Redis; durable status lives in PostgreSQL.

## Alternatives considered

| Alternative | Trade-off |
|---|---|
| Synchronous processing in the request | Simplest, but long requests, timeouts, and no retry. |
| Redis-backed queue (Upstash) | No extra AWS service and fine for the free tier, but weaker durability and no built-in DLQ semantics. Acceptable fallback for MVP. |
| Spring `@Async` in-process | No durability; jobs lost on restart. |
| AWS Step Functions / EventBridge | More orchestration than this workload needs. |

## Consequences

- Users get immediate `202 Accepted` responses and poll for progress.
- Retries and failure isolation through SQS redelivery and DLQs; DLQ depth must be monitored.
- Requires idempotent job handlers and an IAM role with SQS permissions.
- API and worker can scale independently in production (separate ECS services).
