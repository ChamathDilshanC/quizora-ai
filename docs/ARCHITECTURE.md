# Quizora AI — System Architecture

| Field | Value |
|---|---|
| Document | `docs/ARCHITECTURE.md` |
| Author | ChamathDilshanC |
| Created | 2026-12-09 |
| Last Modified | 2026-12-13 |
| Governance | Project Engineering Governance V3.2 ([AGENTS.md](../AGENTS.md)) |
| Lifecycle stage | Backend, database, infrastructure and frontend code implemented; nothing deployed |

---

## 1. Purpose and Status Legend

**Quizora AI** turns user-uploaded study material (PDF, DOCX, notes) into multiple-choice quizzes with Retrieval-Augmented Generation (RAG), scores answers on the server, and explains every answer with the source passage.

Related documents: [PRD.md](PRD.md) (requirements), [AI_SYSTEM.md](AI_SYSTEM.md) (RAG and models), [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md) (UI), [ADR/](ADR/) (decisions).

| Label | Meaning |
|---|---|
| **Implemented** | Present in the repository. |
| **Verified** | Confirmed through an actual executed check. |
| **Proposed** | Recommended design, not implemented yet. |
| **Assumption** | Reasonable but unconfirmed. |
| **Open Question** | Needs a decision. |

Evidence baseline (2026-12-09):

| Area | Status |
|---|---|
| Backend API and worker, database schema | Implemented. Verified locally and in CI with real PostgreSQL + pgvector and Redis, and with emulators for SQS, S3 and sign-in |
| Calls to Amazon Bedrock (Claude, Titan) | Implemented. **Not verified** against the real service; tests use a local stand-in |
| Terraform (`dev`, `prod`, `bootstrap`) | Implemented. Verified with `validate`, a read-only `plan`, TFLint and Checkov. **Never applied** |
| CI | Implemented in `quizora-backend`, `quizora-infra` and `quizora-frontend` |
| Deployment workflow | Implemented, never run |
| Frontend (Next.js) | Implemented. Verified locally end to end against the backend's Docker Compose stack (mock sign-in, S3Mock, stub model). **Not verified** with a real Cognito pool; not deployed |

---

## 2. System Context

One kind of end user: a learner who uploads documents and takes quizzes. The browser talks only to the Quizora API, except for sign-in and the direct file upload.

```mermaid
flowchart LR
    learner(["Learner<br/>(web browser)"])
    idp["Amazon Cognito<br/>sign-in, tokens"]
    fe["Quizora Frontend<br/>Next.js (Vercel hosting Proposed)"]
    be["Quizora Backend<br/>Spring Boot on AWS"]
    ai["Amazon Bedrock<br/>Claude Haiku 5.5 + Titan Embeddings V2"]

    learner -->|HTTPS| fe
    learner -->|sign-in| idp
    fe -->|"REST + access token"| be
    learner -->|"file upload<br/>(presigned URL)"| s3[("Amazon S3")]
    be --> s3
    be --> ai
    be -.->|"JWKS"| idp
```

| ID | Capability | Requirements | Status |
|---|---|---|---|
| CAP-1 | Upload documents and index them | FR-002–FR-006 | Implemented (API and UI) |
| CAP-2 | Generate a quiz from a document or a topic | FR-007–FR-010 | Implemented (API and UI) |
| CAP-3 | Submit answers, receive a server-calculated score | FR-011–FR-012 | Implemented (API and UI) |
| CAP-4 | Explanation and source passage per question | FR-013 | Implemented (API and UI) |
| CAP-5 | Attempt history | FR-014 | Implemented (API and UI) |

---

## 3. System Boundaries

| Inside the system (owned) | Outside the system (integrated) |
|---|---|
| Spring Boot API and worker | Amazon Cognito |
| PostgreSQL schema | Amazon Bedrock |
| S3 bucket, SQS queues, Redis keys | AWS platform, Redis provider |
| Terraform and GitHub Actions workflows | GitHub |
| Next.js frontend | Vercel (Proposed host) |

**Trust boundary rules:**

1. The browser is untrusted. It never receives correct answers or explanations before submission, or any server credential.
2. Uploaded files are untrusted: type, size, character and time limits apply.
3. Document text sent to the model, and model output, are untrusted; output is validated before storage.

---

## 4. Container View

```mermaid
flowchart TB
    browser["Browser"]

    subgraph AWS
        app["Spring Boot application<br/>HTTP API + SQS worker"]
        sqs[["SQS<br/>ingest-jobs, generate-jobs<br/>+ dead-letter queues"]]
        s3[("S3<br/>uploads, backups")]
        pg[("PostgreSQL + pgvector")]
        params["SSM Parameter Store"]
        bedrock["Bedrock"]
    end

    redis[("Redis<br/>progress, daily limits")]

    browser -->|"REST + token"| app
    browser -->|"presigned PUT"| s3
    app --> pg
    app --> s3
    app -->|publish| sqs
    sqs -->|consume| app
    app --> redis
    app --> bedrock
    params -.->|configuration and secrets| app
```

**Modular monolith.** One artifact with feature modules. It always serves HTTP and consumes the queues when `WORKER_ENABLED=true`. `dev` runs one instance doing both; `prod` runs separate `api` and `worker` services.

Parsing, embedding and generation run off the request path, so no HTTP request waits for a model.

---

## 5. Technology Inventory

| Layer | Technology | Status |
|---|---|---|
| Backend | Java 21, Spring Boot 4.1, Spring Security, Maven | Implemented |
| Persistence | Spring `JdbcClient` (no JPA) ([ADR-0006](ADR/0006-jdbc-exact-vector-search.md)) | Implemented |
| Database + vectors | PostgreSQL 17 + pgvector ([ADR-0002](ADR/0002-postgresql-pgvector-single-store.md)) | Implemented |
| Migrations | Flyway | Implemented |
| Document parsing | Apache Tika (PDF and DOCX parsers) | Implemented |
| Models | Claude Haiku 5.5 (Anthropic Java SDK on Bedrock), Titan Text Embeddings V2 ([ADR-0004](ADR/0004-bedrock-claude-and-titan.md)) | Implemented, not verified against AWS |
| Authentication | Amazon Cognito ([ADR-0005](ADR/0005-cognito-authentication.md)) | Implemented, not verified against a real pool |
| Files, jobs | Amazon S3, Amazon SQS ([ADR-0003](ADR/0003-sqs-async-processing.md)) | Implemented |
| Cache / limits | Redis | Implemented |
| Infrastructure as code | Terraform, AWS provider 6 ([ADR-0007](ADR/0007-deployment-topology.md)) | Implemented, not applied |
| CI/CD | GitHub Actions, ECR | Implemented; deployment not run |
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, TailGrids, goey-toast, oidc-client-ts, TanStack Query ([ADR-0008](ADR/0008-frontend-stack.md)) | Implemented; Vercel hosting Proposed |

---

## 6. Repository and Module Map

Parent repository with Git submodules ([ADR-0001](ADR/0001-git-submodule-repository-structure.md)).

```text
quizora-ai/                   # documentation and governance
├── frontend/                 # submodule: Next.js
│   └── src/
│       ├── app/              # routes: (app) signed-in shell, (focus) quiz player, auth/callback
│       ├── components/       # tailgrids/ (generated) + feature components
│       └── lib/              # api/ client, auth/ (OIDC), queries, upload, quiz draft
├── backend/                  # submodule: Spring Boot
│   └── src/main/java/io/github/chamathdilshanc/quizora/
│       ├── auth/             # security configuration, token validation
│       ├── document/         # presigned uploads, document records
│       ├── ingestion/        # extraction, chunking, embedding
│       ├── chunk/            # chunk storage and vector search
│       ├── quiz/             # passage selection, generation, validation
│       ├── attempt/          # scoring, history
│       ├── jobs/             # SQS, retries, progress
│       ├── ai/               # model adapters and offline stub
│       └── common/           # errors, configuration, limits
└── infra/                    # submodule: Terraform
    ├── bootstrap/
    ├── envs/{dev,prod}/
    └── modules/              # network, storage, queue, auth, ecr, app_iam,
                              # ec2_app, ecs_app, rds, github_deploy, monitoring
```

**Dependency rule:** feature modules (`document`, `ingestion`, `quiz`, `attempt`) may use `ai`, `chunk`, `jobs`, `common` and each other's public service API, never another module's repository. `ai` and `common` depend on no feature module.

**Layers:** transport (controllers, queue consumer, DTOs) → application services → domain rules (scoring, validation, chunking, upload policy) → persistence and adapters.

---

## 7. External Integrations

| Integration | Used by | Failure behaviour |
|---|---|---|
| Cognito | `auth` | No valid access token → `401` |
| S3 | `document`, `ingestion` | Missing or unacceptable object → `400` |
| SQS | `jobs` | Publish fails → record marked `FAILED`, `503`; consume failures retried then dead-lettered |
| Redis | `jobs`, `common` | Daily limits fail closed (`503`); progress falls back to database status |
| Bedrock | `ai` | SDK retries throttling and server errors; the job is then retried; refusals and client errors are permanent |

---

## 8. End-to-End Data Flows

### 8.1 Upload and ingest

```mermaid
sequenceDiagram
    autonumber
    participant FE as Client
    participant API as API
    participant S3 as S3
    participant Q as SQS ingest-jobs
    participant W as Worker
    participant DB as PostgreSQL
    participant B as Bedrock (Titan)

    FE->>API: POST /documents/upload-url (name, type, size)
    API->>API: Type, size and daily URL limit
    API-->>FE: Presigned PUT URL + key under users/{userId}/
    FE->>S3: PUT file (signed content type and length)
    FE->>API: POST /documents (s3Key, title)
    API->>S3: HeadObject
    API->>DB: Insert document (UPLOADED)
    API->>Q: documentId
    API-->>FE: 202
    Q->>W: Job
    W->>DB: PROCESSING
    W->>S3: Download
    W->>W: Extract text, split into chunks
    W->>B: Embed
    W->>DB: Replace chunks and set READY (one transaction)
```

### 8.2 Quiz generation

```mermaid
sequenceDiagram
    autonumber
    participant FE as Client
    participant API as API
    participant Q as SQS generate-jobs
    participant W as Worker
    participant DB as PostgreSQL + pgvector
    participant B as Bedrock

    FE->>API: POST /quizzes
    API->>DB: Document owned and READY
    API->>API: Daily limit
    API->>DB: Insert quiz (GENERATING)
    API->>Q: quizId
    API-->>FE: 202
    Q->>W: Job
    alt Topic given
        W->>B: Embed topic
        W->>DB: Nearest chunks of this document
    else No topic
        W->>DB: Chunks spread across the document
    end
    W->>B: Claude: numbered passages + JSON schema
    B-->>W: Candidate questions
    W->>W: Validate, top up once, shuffle options
    W->>DB: Insert questions and set READY (one transaction)
```

### 8.3 Answering and scoring

```mermaid
sequenceDiagram
    autonumber
    participant FE as Client
    participant API as API
    participant DB as PostgreSQL

    FE->>API: GET /quizzes/{id}
    API-->>FE: Question text and options only
    FE->>API: POST /quizzes/{id}/attempts (Idempotency-Key)
    API->>DB: Load correct answers
    API->>API: Score
    API->>DB: Insert attempt and answers (one transaction)
    API-->>FE: Score, correct answers, explanations, source passages
```

---

## 9. Database

Source of truth: `backend/src/main/resources/db/migration/`.

```mermaid
erDiagram
    documents ||--o{ chunks : "split into"
    documents ||--o{ quizzes : "source of"
    quizzes ||--o{ questions : contains
    chunks |o--o{ questions : "cited by"
    quizzes ||--o{ attempts : "taken as"
    attempts ||--o{ attempt_answers : records
    questions ||--o{ attempt_answers : "answered in"

    documents {
        uuid id PK
        text user_id
        text title
        text s3_key UK
        text content_type
        bigint size_bytes
        text status
        text failure_reason
    }
    chunks {
        uuid id PK
        uuid document_id FK
        int chunk_index
        text content
        vector embedding "1024"
    }
    quizzes {
        uuid id PK
        text user_id
        uuid document_id FK
        text topic
        text difficulty
        int requested_count
        int question_count
        text status
        text failure_reason
    }
    questions {
        uuid id PK
        uuid quiz_id FK
        int position
        text text
        jsonb options
        smallint correct_index
        text explanation
        uuid source_chunk_id FK
    }
    attempts {
        uuid id PK
        uuid quiz_id FK
        text user_id
        int score
        int total
        text idempotency_key
        timestamptz submitted_at
    }
    attempt_answers {
        uuid id PK
        uuid attempt_id FK
        uuid question_id FK
        smallint selected_index "null = unanswered"
        boolean is_correct
    }
```

- Status values: documents `UPLOADED`, `PROCESSING`, `READY`, `FAILED`; quizzes `GENERATING`, `READY`, `FAILED`.
- CHECK constraints enforce statuses, exactly four options, indexes 0–3 and `score <= total`.
- `UNIQUE(user_id, idempotency_key)` makes attempt submission idempotent.
- `user_id` is the token's subject; there is no local `users` table.
- No approximate vector index: every search is limited to one document ([ADR-0006](ADR/0006-jdbc-exact-vector-search.md)).
- Changing the embedding model or dimension requires a migration and re-embedding every chunk.

---

## 10. API Contract

Base path `/api/v1`. All endpoints need `Authorization: Bearer <access token>`. Another user's resource returns `404`. The generated schema is [openapi.json](https://github.com/ChamathDilshanC/quizora-backend/blob/main/docs/openapi.json).

| Method | Path | Purpose | Success |
|---|---|---|---|
| `POST` | `/documents/upload-url` | `{fileName, contentType, sizeBytes}` → presigned URL | `200` |
| `POST` | `/documents` | `{s3Key, title}` → register and queue | `202` |
| `GET` | `/documents` | Own documents (paged) | `200` |
| `GET` | `/documents/{id}` | One document | `200` |
| `GET` | `/documents/{id}/status` | Status, stage, percent, failure reason | `200` |
| `POST` | `/documents/{id}/retry` | Retry a failed ingest | `202` |
| `POST` | `/quizzes` | `{documentId, questionCount 1–20, difficulty, topic?}` | `202` |
| `GET` | `/quizzes?documentId=` | Own quizzes (paged) | `200` |
| `GET` | `/quizzes/{id}` | Status, progress, questions **without answers** | `200` |
| `POST` | `/quizzes/{id}/retry` | Retry a failed generation | `202` |
| `POST` | `/quizzes/{id}/attempts` | `{answers:[{questionId, selectedIndex}]}` + `Idempotency-Key` | `201` |
| `GET` | `/attempts` | History (paged) | `200` |
| `GET` | `/attempts/{id}` | Attempt with answers, explanations, sources | `200` |

- Pagination: `page` ≥ 0, `size` 1–50.
- Errors: RFC 9457 Problem Details with `traceId`. `400` validation, `401`, `404`, `409` wrong state, `429` with `Retry-After`, `503` dependency unavailable.
- Request bodies are limited to 256 KB and must declare their length (`411` otherwise).

---

## 11. Authentication and Authorization

- The frontend signs users in with the Cognito authorization code flow with PKCE and sends the **access token**.
- The backend verifies signature, issuer and expiry with the pool's keys, and that the token is an access token issued to our client (`client_id`, or `aud` for other OIDC providers).
- One role (learner). Ownership is enforced in service queries.
- Upload URLs are issued only under `users/{userId}/`; other keys are rejected.
- Local development uses a mock OAuth server; the application has no authentication bypass.

**Frontend sign-in (Implemented, [ADR-0008](ADR/0008-frontend-stack.md)):**

- `oidc-client-ts` runs the code flow with PKCE. The callback route is `/auth/callback`, so `<origin>/auth/callback` must be in the app client's callback URLs (infra `auth_callback_urls`).
- Sign-out sends `logout_uri=<origin>` (no trailing slash), which must exactly match an entry in `auth_logout_urls`. Cognito's discovery document has no end-session endpoint, so the frontend reads it from `NEXT_PUBLIC_AUTH_LOGOUT_ENDPOINT` (`https://<hosted-domain>/logout`).
- Tokens are kept in `sessionStorage` (per tab, never cookies) and sent as `Authorization: Bearer`. A `401` triggers one refresh with the refresh token and one retry; if that fails, the user is sent to sign in again.
- The frontend sends `Idempotency-Key` on attempt submission and keeps the key with the in-progress answers, so a retried submission returns the first result.
- The backend's CORS allows the frontend origin, the `Authorization`, `Content-Type` and `Idempotency-Key` headers, and exposes `X-Trace-Id` and `Retry-After`; the UI shows the trace ID as an error reference and the reset time for `429`.

---

## 12. Jobs, Retries and Idempotency

| Queue | Message | Dead-letter after |
|---|---|---|
| `ingest-jobs` | document ID | 3 receives |
| `generate-jobs` | quiz ID | 3 receives |

- Visibility timeout 5 minutes, extended while a job runs.
- Permanent failures (unreadable file, model refusal) mark the record `FAILED` and delete the message.
- Other failures are retried with a growing delay; the last attempt marks the record `FAILED`.
- A reaper marks records stuck for 30 minutes as `FAILED`; users can retry.

| Operation | Idempotency |
|---|---|
| Register upload | Unique `s3_key` returns the existing document |
| Ingest job | `READY` documents are skipped; chunks replaced in one transaction under a row lock |
| Generation job | Only `GENERATING` quizzes are processed, under a row lock |
| Submit attempt | Same `Idempotency-Key` returns the first result, so answers cannot change after reveal |

---

## 13. Caching and Limits

| Redis key | Content | TTL |
|---|---|---|
| `job:{INGEST\|GENERATE}:{id}` | Progress stage and percent | 1 hour |
| `ratelimit:{action}:{userId}:{date}` | Daily counters: `upload-url`, `upload`, `quiz` | 2 days |

Defaults per user per UTC day: 40 upload URLs, 20 uploads, 10 quiz generations. PostgreSQL is the source of truth for status; quiz content is not cached.

---

## 14. Configuration and Secrets

All configuration comes from environment variables, validated at startup; the list is in the backend's [.env.example](https://github.com/ChamathDilshanC/quizora-backend/blob/main/.env.example). The `local` profile points at Docker Compose emulators.

- In AWS, settings and secrets come from SSM Parameter Store (and Terraform for ECS environment values).
- Database passwords and the Redis URL are written with write-only arguments and are not in Terraform state.
- AWS access uses IAM roles; GitHub Actions deploys through OIDC. No long-lived keys.
- Logs carry IDs, counts and durations, never tokens or document text.

---

## 15. Observability

- Logs with a trace ID (`X-Trace-Id` for requests, job ID for workers), token usage per model call, ingest and generation durations. Plain text format; structured JSON is Proposed.
- Health: `/actuator/health`, with liveness and readiness probes.
- Alarms: dead-letter messages, instance status checks (`dev`), API 5xx (`prod`), monthly budget.
- Metrics dashboards and tracing: Proposed.

---

## 16. Testing

| Level | Scope | Status |
|---|---|---|
| Unit | Chunker, extractor, upload policy, validator, scorer, token rules, model request format, queue retry rules | Implemented |
| Integration | Full flows on PostgreSQL + pgvector, Redis, ElasticMQ, S3Mock: secrecy, ownership, limits, idempotency, failures | Implemented |
| Smoke | `local/smoke_test.py` against a running stack | Implemented |
| AI evaluation | Question quality on a fixed document set | Proposed — **no quality evidence exists yet** |
| Load | Latency and capacity | Proposed |
| Frontend unit and component | API client (refresh, Problem Details), formatting, upload checks, quiz draft, quiz form validation, status and answer components (Vitest, 35 tests) | Implemented |
| Frontend end-to-end | Browser flow sign-in → upload → generate → answer → results → history → sign-out | Verified manually on 2026-12-13 against the local stack; automated Playwright suite Proposed |

---

## 17. Deployment Topology

Implemented in Terraform; never applied. Region `ap-south-1`.

### 17.1 `dev`: single server

```mermaid
flowchart LR
    user(["Client"]) --> eip["Elastic IP"]
    subgraph EC2["EC2 t3.small (Docker Compose)"]
        caddy["Caddy<br/>TLS"]
        app["Spring Boot<br/>API + worker"]
        pg[("PostgreSQL + pgvector<br/>separate EBS volume")]
        redis[("Redis")]
    end
    eip --> caddy --> app
    app --> pg
    app --> redis
    app --> aws["S3 · SQS · Bedrock"]
    pg -->|nightly dump| s3[("S3 backups")]
```

### 17.2 `prod`: high availability

```mermaid
flowchart LR
    user(["Client"]) --> alb["Load balancer<br/>ACM certificate"]
    subgraph VPC
        alb --> api["Fargate api<br/>2–4 tasks"]
        worker["Fargate worker<br/>1–3 tasks"]
        rds[("RDS PostgreSQL<br/>Multi-AZ, private")]
    end
    api --> rds
    worker --> rds
    api --> sqs[["SQS + DLQ"]]
    sqs --> worker
    api --> redis[("Managed Redis")]
    worker --> redis
```

No NAT gateway: Fargate tasks have public IPs and accept traffic only from the load balancer.

### 17.3 Delivery

1. Pull requests run CI (format, tests, image scan, secret scan; Terraform checks).
2. Merging does **not** deploy.
3. A maintainer runs the Deploy workflow, which tests, pushes an image tagged with the commit SHA, and rolls it out. On EC2 it runs one restricted SSM document with automatic rollback; on ECS it registers new task revisions with the circuit breaker.

---

## 18. Security and Cost Controls

Security (implemented in code; infrastructure items take effect when applied):

- Answers are absent from pre-submission response types.
- Ownership checks on every user-data query.
- Private, encrypted bucket; short-lived presigned URLs with signed size and type.
- Parser limits against hostile files; passages marked as data in prompts; validated model output.
- Only ports 80 and 443 are public; no SSH; IMDSv2 required; least-privilege roles.

Cost:

- Daily limits, at most 12 passages and 16,000 output tokens per generation call, at most two calls per quiz.
- Monthly AWS budget alert; `dev` avoids load balancer, NAT gateway and RDS.
- `dev` is still billed hourly (server, volumes, public IP) when running.

---

## 19. Trade-offs and Risks

| Decision | Alternative | Reason |
|---|---|---|
| pgvector in PostgreSQL | Vector database | One store, transactional, cheaper |
| Exact search per document | HNSW index | A filtered approximate index loses recall; documents are small |
| SQS | Redis queue | Managed retries and dead-lettering |
| Own model interfaces | Spring AI | Two small calls; direct SDKs expose the options we need |
| Single server for `dev` | Fargate from the start | Much lower cost |

| Risk | Mitigation / status |
|---|---|
| Wrong or ambiguous questions | Validation and source citation; **evaluation set still missing** |
| Bedrock behaviour differs from the local stand-in | Run a real end-to-end test on first deployment |
| Global inference processes prompts outside the region | Documented; use a regional profile if data residency matters |
| AI cost spikes | Daily limits, token caps, budget alert |
| Single server failure | Accepted for `dev`; backups and a separate data volume |
| Malicious uploads | Limits and timeouts; parsing is not process-isolated |
| AWS Free plan account closure | Decide upgrade or migration before credits end (Open Question) |

---

## 20. Architectural Decisions

| ADR | Decision | Status |
|---|---|---|
| [ADR-0001](ADR/0001-git-submodule-repository-structure.md) | Parent repository with submodules | Accepted |
| [ADR-0002](ADR/0002-postgresql-pgvector-single-store.md) | PostgreSQL + pgvector as the single store | Accepted |
| [ADR-0003](ADR/0003-sqs-async-processing.md) | SQS for asynchronous work | Accepted |
| [ADR-0004](ADR/0004-bedrock-claude-and-titan.md) | Claude and Titan on Bedrock, without Spring AI | Accepted |
| [ADR-0005](ADR/0005-cognito-authentication.md) | Amazon Cognito | Accepted |
| [ADR-0006](ADR/0006-jdbc-exact-vector-search.md) | JDBC and exact vector search | Accepted |
| [ADR-0007](ADR/0007-deployment-topology.md) | Single server for `dev`, Fargate + RDS for `prod` | Accepted |
| [ADR-0008](ADR/0008-frontend-stack.md) | Frontend stack: TailGrids, goey-toast, oidc-client-ts, TanStack Query | Accepted |

---

## 21. Open Questions

| # | Question |
|---|---|
| OQ-6 | Upgrade or migrate before the AWS Free plan ends? |
| OQ-8 | Should users be able to delete documents, and what happens to quizzes and history? (No delete endpoint yet.) |
| OQ-9 | Is processing outside `ap-south-1` through global inference acceptable for users' documents? |
| OQ-10 | Which domain name will the API and web app use? |

Resolved: identity provider (ADR-0005), models (ADR-0004), database for `dev` (ADR-0007), vector access (ADR-0006), upload limits (20 MB; PDF, DOCX, TXT, Markdown).

---

## 22. Roadmap

- [x] Local environment, upload and ingest pipeline, generation, scoring, history
- [x] Terraform for `dev` and `prod`, CI, deployment workflow
- [ ] Apply `dev`, run the first deployment, verify real Bedrock and Cognito behaviour
- [ ] Question quality evaluation set
- [x] Next.js frontend (local)
- [ ] Deploy the frontend (Vercel) and verify sign-in with the real Cognito pool
- [ ] Document deletion and privacy notice
