# Quizora AI — Documentation Index

| Field | Value |
|---|---|
| Author | ChamathDilshanC |
| Created | 2026-12-09 |
| Last Modified | 2026-12-13 |

This folder holds project-wide documentation for Quizora AI. The backend, database, infrastructure and frontend code are implemented and verified locally; nothing is deployed. Labels show what is implemented, verified or only proposed.

## Status legend

| Label | Meaning |
|---|---|
| **Implemented** | Present in the repository. |
| **Verified** | Confirmed by an actual executed check. |
| **Proposed** | Recommended, not implemented. |
| **Assumption** | Reasonable but unconfirmed. |
| **Open Question** | Needs a future decision. |

## Recommended reading order

1. [../AGENTS.md](../AGENTS.md) — canonical engineering policy (and [../CLAUDE.md](../CLAUDE.md) for Claude Code).
2. [../README.md](../README.md) — project overview and setup.
3. [PRD.md](PRD.md) — what we are building and why.
4. [ARCHITECTURE.md](ARCHITECTURE.md) — how the system is built.
5. [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md) — UI tokens, components, and accessibility (UI work).
6. [AI_SYSTEM.md](AI_SYSTEM.md) — RAG pipeline, prompts, evaluation, cost (AI work).
7. [CODING_STANDARDS.md](CODING_STANDARDS.md) — code conventions.
8. [QUALITY_GATES.md](QUALITY_GATES.md) — checks required before merge.
9. [../CONTRIBUTING.md](../CONTRIBUTING.md) — contribution workflow.

## Required documentation

| Document | Purpose |
|---|---|
| [../README.md](../README.md) | Project overview, stack, structure, setup |
| [../AGENTS.md](../AGENTS.md) | Canonical policy for agents and contributors |
| [../CLAUDE.md](../CLAUDE.md) | Claude Code entry point |
| [../CONTRIBUTING.md](../CONTRIBUTING.md) | How to contribute |
| [../CONTRIBUTORS.md](../CONTRIBUTORS.md) | Maintainer roster |
| [PRD.md](PRD.md) | Product requirements (`FR-xxx`) |
| [ARCHITECTURE.md](ARCHITECTURE.md) | System architecture |
| [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md) | Design system |

## Selected additional documentation

| Document | Purpose |
|---|---|
| [AI_SYSTEM.md](AI_SYSTEM.md) | AI providers, retrieval, prompts, validation, evaluation, privacy, cost |
| [CODING_STANDARDS.md](CODING_STANDARDS.md) | Headers, documentation, naming, formatting, boundaries |
| [QUALITY_GATES.md](QUALITY_GATES.md) | Current and proposed checks, thresholds, merge conditions |

## Architecture decision records

| ADR | Title | Status |
|---|---|---|
| [ADR-0001](ADR/0001-git-submodule-repository-structure.md) | Parent repository with Git submodules | Accepted |
| [ADR-0002](ADR/0002-postgresql-pgvector-single-store.md) | PostgreSQL + pgvector as the single data and vector store | Accepted |
| [ADR-0003](ADR/0003-sqs-async-processing.md) | AWS SQS for asynchronous ingest and MCQ generation | Accepted |
| [ADR-0004](ADR/0004-bedrock-claude-and-titan.md) | Claude and Titan on Amazon Bedrock, without Spring AI | Accepted |
| [ADR-0005](ADR/0005-cognito-authentication.md) | Amazon Cognito for authentication | Accepted |
| [ADR-0006](ADR/0006-jdbc-exact-vector-search.md) | JDBC persistence and exact vector search | Accepted |
| [ADR-0007](ADR/0007-deployment-topology.md) | Single server for dev, Fargate and RDS for prod | Accepted |
| [ADR-0008](ADR/0008-frontend-stack.md) | Frontend stack: TailGrids, goey-toast, oidc-client-ts, TanStack Query | Accepted |

## Module documentation (submodules)

| Module | README | Agent guide |
|---|---|---|
| Frontend | [quizora-frontend/README.md](https://github.com/ChamathDilshanC/quizora-frontend/blob/main/README.md) | [AGENTS.md](https://github.com/ChamathDilshanC/quizora-frontend/blob/main/AGENTS.md) |
| Backend | [quizora-backend/README.md](https://github.com/ChamathDilshanC/quizora-backend/blob/main/README.md) | [AGENTS.md](https://github.com/ChamathDilshanC/quizora-backend/blob/main/AGENTS.md) |
| Infrastructure | [quizora-infra/README.md](https://github.com/ChamathDilshanC/quizora-infra/blob/main/README.md) | [AGENTS.md](https://github.com/ChamathDilshanC/quizora-infra/blob/main/AGENTS.md) |

In a local clone with submodules initialized, the same files are at `frontend/`, `backend/`, and `infra/`.

## Not created

- **Brand Book** — not requested; created only on explicit request (see [../AGENTS.md](../AGENTS.md)).
- **CHANGELOG.md** — added once there are user-visible releases.
- **API_SPEC.md, DATABASE_SCHEMA.md, SECURITY.md, DEPLOYMENT.md** — not needed: the API schema is generated in the backend (`docs/openapi.json`), the schema lives in its migrations, deployment steps are in the infra README, and [ARCHITECTURE.md](ARCHITECTURE.md) covers the rest.
