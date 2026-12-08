# Quizora AI — System Architecture

| Field | Value |
|---|---|
| Document | `docs/ARCHITECTURE.md` |
| Author | ChamathDilshanC |
| Created | 2026-12-09 |
| Last Modified | 2026-12-09 |
| Governance | Project Engineering Governance V3.2 ([AGENTS.md](../AGENTS.md)) |
| Lifecycle stage | Greenfield — design only, no application code yet |

---

## 1. Purpose and Status Legend

This document describes the target technical architecture of **Quizora AI**: a web system that turns user-uploaded study material (PDF, DOCX, notes) into multiple-choice quizzes with Retrieval-Augmented Generation (RAG), scores answers on the server, and explains every answer with a citation to the source document.

The repositories have no application code, infrastructure code, or CI configuration yet. **Everything in this document is Proposed** unless marked otherwise. Update the status labels as parts are built and checked.

Related documents: [PRD.md](PRD.md) (requirements), [AI_SYSTEM.md](AI_SYSTEM.md) (RAG and LLM details), [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md) (UI), [ADR/](ADR/) (decisions).

| Label | Meaning |
|---|---|
| **Implemented** | Present in the repository. |
| **Verified** | Confirmed through an actual executed check. |
| **Proposed** | Recommended design, not implemented yet. |
| **Assumption** | Reasonable but unconfirmed. |
| **Open Question** | Needs a decision before or during implementation. |

Current evidence baseline (2026-12-09):

| Area | Status |
|---|---|
| Parent repository `quizora-ai` | Implemented — documentation and governance only |
| Frontend submodule `frontend/` (`quizora-frontend`) | Implemented as a repository — README and agent guides only, no code |
| Backend submodule `backend/` (`quizora-backend`) | Implemented as a repository — README and agent guides only, no code |
| Infrastructure submodule `infra/` (`quizora-infra`) | Implemented as a repository — README and agent guides only, no Terraform |
| CI/CD (`.github/workflows/`) | Not present in any repository |

---

## 2. System Context

Quizora AI has one kind of end user: a learner who uploads documents and takes quizzes generated from them. The browser talks only to the Quizora backend API. The backend is the single gateway to storage, queues, cache, and AI providers, which keeps secrets and correct answers on the server.

```mermaid
flowchart LR
    learner(["Learner<br/>(web browser)"])
    idp["Identity provider<br/>(Auth.js / Clerk / Cognito)"]
    fe["Quizora Frontend<br/>Next.js on Vercel"]
    be["Quizora Backend<br/>Spring Boot on AWS"]
    llm["LLM provider<br/>(Claude via Anthropic API / Bedrock, or OpenAI)"]
    emb["Embedding provider<br/>(OpenAI / Bedrock Titan)"]

    learner -->|HTTPS| fe
    learner -->|sign-in| idp
    fe -->|"REST + JWT"| be
    learner -->|"direct file upload<br/>(presigned URL)"| s3[("AWS S3")]
    be --> s3
    be --> llm
    be --> emb
    be -.->|"JWKS / token validation"| idp
```

### Primary capabilities (Proposed)

| ID | Capability |
|---|---|
| CAP-1 | Upload documents and index them in a vector database. |
| CAP-2 | Generate an MCQ quiz from a whole document or from a chosen topic within it. |
| CAP-3 | Submit answers and receive a server-calculated score. |
| CAP-4 | Show an explanation and the source document passage for every question. |
| CAP-5 | Show history of previous attempts and scores. |

Functional requirements with stable IDs are in [PRD.md](PRD.md): CAP-1 → FR-002–FR-006, CAP-2 → FR-007–FR-010, CAP-3 → FR-011–FR-012, CAP-4 → FR-013, CAP-5 → FR-014.

---

## 3. System Boundaries

| Inside the system (owned) | Outside the system (integrated) |
|---|---|
| Next.js frontend | Identity provider (Auth.js, Clerk, or Cognito — Open Question) |
| Spring Boot API and background worker | LLM API (Anthropic / Bedrock / OpenAI) |
| PostgreSQL + pgvector schema | Embedding API (OpenAI / Bedrock Titan) |
| S3 bucket, SQS queues, Redis keys | Vercel platform, Upstash platform, AWS account |
| Terraform modules and environments | GitHub (source, Actions runners) |
| GitHub Actions workflows | |

**Trust boundary rules (Proposed):**

1. The browser is untrusted. It never receives `correct_index`, explanations before submission, API keys, or database credentials.
2. Uploaded files are untrusted input. They are parsed in the backend with size, type, and time limits.
3. Document text sent to the LLM is untrusted. LLM output is treated as untrusted data and validated against a strict schema before storage.

---

## 4. Current Architecture

No architecture is implemented. The project is at the design stage. Sections 5 onward describe the proposed architecture.

---

## 5. Proposed Architecture

### 5.1 Container view

```mermaid
flowchart TB
    subgraph Client
        browser["Browser"]
    end

    subgraph Vercel
        fe["Next.js App Router<br/>TypeScript, Tailwind, shadcn/ui"]
    end

    subgraph AWS
        api["Spring Boot API<br/>(REST, Spring Security)"]
        worker["Spring Boot Worker<br/>(SQS listeners)"]
        sqs[["SQS<br/>ingest-jobs / generate-jobs<br/>+ dead-letter queues"]]
        s3[("S3<br/>original files (private)")]
        pg[("PostgreSQL + pgvector")]
        secrets["Secrets Manager /<br/>SSM Parameter Store"]
    end

    subgraph Upstash
        redis[("Redis<br/>job status, rate limits, cache")]
    end

    subgraph AIProviders["AI providers"]
        llm["LLM API"]
        emb["Embedding API"]
    end

    browser --> fe
    fe -->|"REST + JWT"| api
    browser -->|"PUT/POST via presigned URL"| s3
    api --> pg
    api --> s3
    api --> sqs
    api --> redis
    api --> llm
    sqs --> worker
    worker --> s3
    worker --> pg
    worker --> redis
    worker --> emb
    worker --> llm
    api -.-> secrets
    worker -.-> secrets
```

### 5.2 Architectural style

- **Modular monolith (Proposed).** One Spring Boot codebase with clear feature modules. The same artifact runs in two roles chosen by Spring profile:
  - `api` profile — serves HTTP requests.
  - `worker` profile — consumes SQS jobs.
  - In the free-tier setup both roles may run in a single process (Assumption: acceptable for MVP load).
- **Asynchronous heavy work.** Parsing, embedding, and MCQ generation run off the request path through SQS, so users never wait on a long HTTP request.
- **Single database for app data and vectors.** pgvector keeps relational data and embeddings in one PostgreSQL instance, avoiding a separate vector database.

---

## 6. Technology Inventory

| Layer | Technology | Responsibility | Status |
|---|---|---|---|
| Frontend | Next.js (App Router), TypeScript, Tailwind CSS, shadcn/ui | UI, upload, quiz, results, history pages | Proposed |
| Frontend hosting | Vercel | Deploy frontend, auto-deploy from GitHub | Proposed |
| Authentication | Auth.js **or** Clerk **or** AWS Cognito | Sign-in, issue JWT sent to backend | Open Question |
| Backend | Java 21, Spring Boot 3, Spring Security | REST API, JWT validation, business logic | Proposed |
| RAG / AI framework | Spring AI (alternative: LangChain4j) | Chunking, embeddings, vector search, LLM calls | Proposed |
| Document parsing | Apache Tika / Apache PDFBox | Extract text from PDF and DOCX | Proposed |
| File storage | AWS S3 | Original uploaded files | Proposed |
| Database + vectors | PostgreSQL + pgvector | Users' documents, chunks, embeddings, quizzes, attempts | Proposed |
| Schema migrations | Flyway (Assumption) | Versioned schema changes | Assumption |
| Background jobs | AWS SQS | Async ingest and MCQ generation | Proposed |
| Cache / rate limiting | Upstash Redis | Job progress, rate limits, idempotency keys, cache | Proposed |
| LLM | Claude (Anthropic API or Bedrock) **or** OpenAI | MCQ generation | Open Question |
| Embeddings | OpenAI `text-embedding-3-small` **or** Bedrock Titan | Convert chunks to vectors | Open Question |
| Infrastructure as Code | Terraform | AWS, Vercel, Upstash resources | Proposed |
| CI/CD | GitHub Actions | Build, test, Docker push, deploy | Proposed |
| Container registry | AWS ECR | Backend Docker images | Proposed |

---

## 7. Repository and Module Map

The project uses a parent repository with Git submodules ([ADR-0001](ADR/0001-git-submodule-repository-structure.md)). Each submodule is an independent repository with its own branches, PRs, and CI.

| Path | Repository | Status |
|---|---|---|
| `/` | [`quizora-ai`](https://github.com/ChamathDilshanC/quizora-ai) | Implemented (docs and governance) |
| `frontend/` | [`quizora-frontend`](https://github.com/ChamathDilshanC/quizora-frontend) | Repository implemented; app Proposed |
| `backend/` | [`quizora-backend`](https://github.com/ChamathDilshanC/quizora-backend) | Repository implemented; app Proposed |
| `infra/` | [`quizora-infra`](https://github.com/ChamathDilshanC/quizora-infra) | Repository implemented; Terraform Proposed |

Proposed internal layout:

```text
quizora-ai/                   # parent repository
├── AGENTS.md, CLAUDE.md, README.md, CONTRIBUTING.md, CONTRIBUTORS.md
├── docs/                     # project documentation (this file), ADRs
├── frontend/                 # submodule: Next.js app (Vercel)
│   └── src/
│       ├── app/              # App Router routes: upload, documents, quiz, results, history
│       ├── components/       # Reusable UI components (shadcn/ui based)
│       └── lib/              # API client, auth helpers, typed DTOs
├── backend/                  # submodule: Spring Boot app (API + worker profiles)
│   └── src/main/java/.../quizora/
│       ├── auth/             # Security config, JWT validation, current-user resolution
│       ├── document/         # Upload URLs, document records, ownership checks
│       ├── ingestion/        # Text extraction, chunking, embedding, pgvector writes
│       ├── quiz/             # Quiz requests, retrieval, LLM prompting, validation
│       ├── attempt/          # Answer submission, scoring, history
│       ├── jobs/             # SQS publishers/listeners, job status in Redis
│       ├── ai/               # LLM and embedding provider adapters
│       └── common/           # Error model, config properties, rate limiting
└── infra/                    # submodule: Terraform
    ├── modules/              # vpc, ec2, ecs, rds, s3, sqs, iam, ecr
    └── envs/
        ├── dev/
        └── prod/
```

CI/CD workflows (`.github/workflows/`) will live in each submodule repository, next to the code they build.

Module dependency rule (Proposed): feature modules (`document`, `ingestion`, `quiz`, `attempt`) may depend on `ai`, `jobs`, and `common`; they must not depend on each other's internals except through service interfaces. `ai` and `common` depend on no feature module.

---

## 8. Application Layers

### 8.1 Backend

| Layer | Responsibility | Examples |
|---|---|---|
| Transport | HTTP controllers, SQS listeners, request/response DTOs, input validation | `QuizController`, `IngestJobListener` |
| Application / service | Use-case orchestration, transactions, ownership checks | `QuizGenerationService`, `ScoringService` |
| Domain | Entities and rules (scoring, MCQ validation) | `Question`, `McqValidator` |
| Persistence | Repositories, SQL, pgvector queries | `ChunkRepository` |
| Adapters | S3, SQS, Redis, LLM, embeddings, Tika | `S3StorageAdapter`, `LlmClient` |

Controllers stay thin; scoring and MCQ validation live in the service/domain layer.

### 8.2 Frontend

| Layer | Responsibility |
|---|---|
| Routes (`app/`) | Pages and layouts: upload, document list, quiz, results, history |
| Components | Presentational UI, loading/empty/error states |
| Data access (`lib/api`) | Typed API client that attaches the JWT; no direct calls to AWS, Redis, DB, or LLM |

---

## 9. Service Responsibilities

| Module | Owns | Does not own |
|---|---|---|
| `auth` | JWT validation, mapping token subject to `user_id` | User credential storage (delegated to identity provider) |
| `document` | Presigned upload URLs, `documents` rows, status transitions, ownership | Text extraction |
| `ingestion` | Extract → chunk → embed → store chunks; progress updates | Quiz logic |
| `quiz` | Chunk selection, prompt building, LLM call, output validation, `quizzes`/`questions` rows | Scoring |
| `attempt` | Answer submission, server-side scoring, `attempts`/`attempt_answers`, history | Question generation |
| `jobs` | Queue publishing/consuming, retries, job status keys in Redis | Business rules of each job |
| `ai` | Provider-neutral interfaces for chat completion and embeddings | Prompt content (owned by `quiz`) |

---

## 10. External Integrations

| Integration | Used by | Purpose | Failure behaviour (Proposed) |
|---|---|---|---|
| Identity provider | Frontend, `auth` | Sign-in, JWT issuance, JWKS | Requests without a valid token get `401` |
| AWS S3 | `document`, `ingestion` | Store original files | Upload confirmation fails if the object is missing or too large |
| AWS SQS | `jobs` | Ingest and generation jobs | Retries, then dead-letter queue |
| Upstash Redis | `jobs`, `common` | Progress, rate limits, idempotency | Rate limiting fails closed for generation; progress falls back to DB status |
| Embedding API | `ingestion`, `quiz` (topic search) | Vectors for chunks and topic queries | Bounded retry with backoff; document marked `FAILED` after final attempt |
| LLM API | `quiz` | MCQ generation | Bounded retry; quiz marked `FAILED` after final attempt |
| Vercel | Frontend | Hosting and preview deployments | — |

AI provider calls go through the `ai` module so the provider can be switched by configuration (Open Question: final provider choice).

---

## 11. End-to-End Data Flows

### 11.1 Document upload and ingest

```mermaid
sequenceDiagram
    autonumber
    actor U as Learner
    participant FE as Frontend
    participant API as Backend API
    participant S3 as S3
    participant Q as SQS ingest-jobs
    participant W as Worker
    participant DB as PostgreSQL + pgvector
    participant R as Redis
    participant E as Embedding API

    U->>FE: Choose file
    FE->>API: POST /api/v1/documents/upload-url (name, type, size)
    API->>API: Validate type and size limits
    API-->>FE: Presigned URL + s3Key (users/{userId}/...)
    FE->>S3: Upload file directly
    FE->>API: POST /api/v1/documents (s3Key, title)
    API->>S3: HeadObject (exists, size, content type)
    API->>DB: Insert documents row (status UPLOADED)
    API->>Q: Send ingest job {documentId}
    API-->>FE: 202 Accepted {documentId}
    Q->>W: Deliver job
    W->>DB: Set status PROCESSING
    W->>S3: Download file
    W->>W: Extract text (Tika / PDFBox)
    W->>W: Split into 500–800 token chunks with overlap
    W->>E: Embed chunks (batched)
    W->>DB: Replace chunks for document (one transaction)
    W->>R: Update progress
    W->>DB: Set status READY (or FAILED)
    loop Polling
        FE->>API: GET /api/v1/documents/{id}/status
        API->>R: Read progress
        API-->>FE: Status + progress
    end
```

### 11.2 MCQ generation

```mermaid
sequenceDiagram
    autonumber
    actor U as Learner
    participant FE as Frontend
    participant API as Backend API
    participant R as Redis
    participant Q as SQS generate-jobs
    participant W as Worker
    participant DB as PostgreSQL + pgvector
    participant E as Embedding API
    participant L as LLM API

    U->>FE: Pick document, question count, difficulty, optional topic
    FE->>API: POST /api/v1/quizzes
    API->>R: Check daily generation limit
    API->>DB: Verify document is READY and owned by user
    API->>DB: Insert quizzes row (status GENERATING)
    API->>Q: Send generate job {quizId}
    API-->>FE: 202 Accepted {quizId}
    Q->>W: Deliver job
    alt Topic given
        W->>E: Embed topic
        W->>DB: Vector similarity search on chunks
    else No topic
        W->>DB: Sample chunks across the whole document
    end
    W->>L: Prompt with chunks + JSON schema
    L-->>W: JSON questions
    W->>W: Validate (4 options, correctIndex 0–3, no duplicates, valid sourceChunkId)
    W->>DB: Insert valid questions, set quiz READY (or FAILED)
    FE->>API: GET /api/v1/quizzes/{id}
    API-->>FE: Questions + options only (no correct answers)
```

LLM output schema (per question):

```json
{
  "question": "string",
  "options": ["string", "string", "string", "string"],
  "correctIndex": 0,
  "explanation": "string",
  "sourceChunkId": "uuid"
}
```

If fewer valid questions come back than requested, the worker may make one follow-up request for the missing count (Proposed); otherwise the quiz is saved with the valid questions and `question_count` reflects the real number.

### 11.3 Answering and scoring

```mermaid
sequenceDiagram
    autonumber
    actor U as Learner
    participant FE as Frontend
    participant API as Backend API
    participant DB as PostgreSQL

    FE->>API: GET /api/v1/quizzes/{id}
    API-->>FE: question text + options (no correct_index, no explanation)
    U->>FE: Select answers and submit
    FE->>API: POST /api/v1/quizzes/{id}/attempts (Idempotency-Key)
    API->>DB: Load correct answers for quiz
    API->>API: Compare and calculate score
    API->>DB: Insert attempts + attempt_answers (one transaction)
    API-->>FE: Score, correct answers, explanations, source passages
```

---

## 12. Database Relationships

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
        text s3_key
        text content_type
        bigint size_bytes
        text status
        timestamptz created_at
    }
    chunks {
        uuid id PK
        uuid document_id FK
        int chunk_index
        text content
        vector embedding
    }
    quizzes {
        uuid id PK
        text user_id
        uuid document_id FK
        text topic
        text difficulty
        int question_count
        text status
        timestamptz created_at
    }
    questions {
        uuid id PK
        uuid quiz_id FK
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
        timestamptz submitted_at
    }
    attempt_answers {
        uuid id PK
        uuid attempt_id FK
        uuid question_id FK
        smallint selected_index
        boolean is_correct
    }
```

| Table | Notes (Proposed) |
|---|---|
| `documents` | `status` ∈ `UPLOADED`, `PROCESSING`, `READY`, `FAILED`. `content_type` and `size_bytes` support upload validation. Index on `(user_id, created_at)`. |
| `chunks` | `embedding vector(N)` with an HNSW index (cosine distance). Unique `(document_id, chunk_index)`. `ON DELETE CASCADE` from `documents`. |
| `quizzes` | Several quizzes per document. `difficulty` ∈ `EASY`, `MEDIUM`, `HARD`. `status` ∈ `GENERATING`, `READY`, `FAILED` supports async generation. |
| `questions` | `correct_index` CHECK 0–3 and never serialized to the client before submission. `source_chunk_id` `ON DELETE SET NULL`. |
| `attempts` | Several attempts per quiz. Index on `(user_id, submitted_at)` for history. |
| `attempt_answers` | One row per answered question. Unique `(attempt_id, question_id)`. |

- `user_id` stores the identity provider's subject claim (Assumption: no local `users` table is needed for MVP).
- Embedding dimension `N` depends on the embedding model: 1536 for OpenAI `text-embedding-3-small`; Bedrock Titan Text Embeddings V2 defaults to 1024. Changing models requires re-embedding every chunk.
- `quizzes.status`, `documents.content_type`, and `documents.size_bytes` are additions to the original idea, needed for async generation and upload validation.
- Spring AI's default `PgVectorStore` uses its own table layout. Using the custom `chunks` table above means querying pgvector through JDBC directly or adapting the store (Open Question).

---

## 13. API Contracts (Proposed)

Base path: `/api/v1`. All endpoints require `Authorization: Bearer <JWT>`. All lookups are scoped to the caller's `user_id`; another user's resource returns `404`.

| Method | Path | Purpose | Success |
|---|---|---|---|
| `POST` | `/documents/upload-url` | Validate file metadata, return presigned upload URL and `s3Key` | `200` |
| `POST` | `/documents` | Confirm upload, create document, enqueue ingest | `202` |
| `GET` | `/documents` | List the caller's documents (paginated) | `200` |
| `GET` | `/documents/{id}/status` | Status and ingest progress | `200` |
| `POST` | `/quizzes` | Request generation `{documentId, questionCount, difficulty, topic?}` | `202` |
| `GET` | `/quizzes/{id}` | Quiz status and questions **without** answers | `200` |
| `POST` | `/quizzes/{id}/attempts` | Submit answers, receive score and explanations | `201` |
| `GET` | `/attempts` | Attempt history (paginated) | `200` |
| `GET` | `/attempts/{id}` | One attempt with answers, explanations, sources | `200` |

Contract rules:

- Response DTOs are separate from entities. The question DTO for an unsubmitted quiz has no `correctIndex` or `explanation` field at all.
- Lists use bounded pagination (`page`, `size` ≤ 50).
- The full contract will be published as OpenAPI in `docs/API_SPEC.md` (planned) once endpoints exist.

---

## 14. Authentication and Authorization

- **Authentication (Proposed):** the frontend signs the user in through the chosen identity provider and sends the JWT to the backend. Spring Security (OAuth2 Resource Server) validates signature, issuer, audience, and expiry on every request using the provider's JWKS.
- **Authorization (Proposed):** single role (`learner`). Every query filters by `user_id` from the token. Ownership is checked in the service layer, not only in controllers.
- **Upload keys:** presigned URLs are generated only for keys under `users/{userId}/`; `POST /documents` rejects any `s3Key` outside the caller's prefix.
- **Open Question:** Auth.js, Clerk, or Cognito. Cognito keeps everything in AWS; Clerk is fastest to integrate; Auth.js needs the frontend to issue backend-verifiable JWTs.

---

## 15. Background Processing and Queues

| Queue | Message | Consumer | Dead-letter queue |
|---|---|---|---|
| `ingest-jobs` | `{ "documentId": "uuid" }` | `ingestion` | `ingest-jobs-dlq` after 3 receives |
| `generate-jobs` | `{ "quizId": "uuid" }` | `quiz` | `generate-jobs-dlq` after 3 receives |

- Messages carry IDs only; the worker loads all other data from the database.
- Visibility timeout is set above the longest expected job time (Assumption: 5 minutes for ingest of a large PDF).
- Why a queue: parsing, embedding, and LLM calls can take tens of seconds and fail intermittently. SQS gives retries and a dead-letter queue without extra servers. Free-tier alternative: a Redis-backed queue (trade-off in Section 26).

---

## 16. Caching Strategy

| Redis key | Content | TTL | Invalidation |
|---|---|---|---|
| `job:doc:{documentId}` | Ingest progress (stage, percent) | 1 hour | Overwritten on each update; DB `status` is the source of truth |
| `job:quiz:{quizId}` | Generation progress | 1 hour | Same as above |
| `ratelimit:gen:{userId}:{yyyy-mm-dd}` | Quiz generations today | 24 hours | Expires at end of window |
| `idem:{userId}:{key}` | Stored response of an attempt submission | 24 hours | Expires |

- Generated quizzes are stored in PostgreSQL and reused; they are not regenerated on every view.
- No response caching of quiz content in Redis for MVP; PostgreSQL reads are sufficient (Assumption).

---

## 17. Configuration and Environment Management

Environments: `local` (Docker Compose), `dev`, `prod`. Configuration comes from environment variables and Spring profiles; no environment-specific values in shared code.

| Variable | Component | Description |
|---|---|---|
| `NEXT_PUBLIC_API_BASE_URL` | Frontend | Backend base URL |
| `AUTH_*` | Frontend | Identity provider settings (depends on choice) |
| `SPRING_PROFILES_ACTIVE` | Backend | `api`, `worker`, or both |
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | Backend | PostgreSQL connection |
| `S3_BUCKET` | Backend | Upload bucket name |
| `SQS_INGEST_QUEUE_URL`, `SQS_GENERATE_QUEUE_URL` | Backend | Queue URLs |
| `REDIS_URL` | Backend | Upstash Redis connection |
| `JWT_ISSUER_URI`, `JWT_AUDIENCE` | Backend | Token validation |
| `LLM_PROVIDER`, `LLM_MODEL`, `LLM_API_KEY` | Backend | MCQ generation |
| `EMBEDDING_PROVIDER`, `EMBEDDING_MODEL`, `EMBEDDING_API_KEY` | Backend | Embeddings |
| `UPLOAD_MAX_BYTES` | Backend | Maximum upload size |
| `QUIZ_DAILY_LIMIT` | Backend | Generations per user per day |

The backend validates required configuration at startup. An `.env.example` with safe placeholders will be kept in each app.

---

## 18. Secrets Boundaries

- Secrets (DB password, LLM and embedding API keys, Redis token) live in AWS Secrets Manager or SSM Parameter Store and are injected at runtime. They are never committed to Git.
- The frontend holds no backend secrets. Only `NEXT_PUBLIC_*` values reach the browser.
- AWS access from EC2/ECS uses IAM roles, not static access keys.
- GitHub Actions deploys to AWS through OIDC role assumption (Proposed) rather than long-lived keys.
- Logs never contain tokens, API keys, authorization headers, or full document text.

---

## 19. Error Handling

- API errors use one JSON shape based on RFC 9457 Problem Details: `type`, `title`, `status`, `detail`, `traceId`.
- Error categories: validation (`400`), authentication (`401`), not found / not owned (`404`), rate limit (`429`), provider or infrastructure failure (`502`/`503`), unexpected (`500`).
- Stack traces are never returned to clients.
- Job failures set `documents.status` or `quizzes.status` to `FAILED`; the frontend shows a retry action.

---

## 20. Retries and Idempotency

| Operation | Retry | Idempotency |
|---|---|---|
| Embedding / LLM calls | Up to 3 tries, exponential backoff with jitter, only on timeouts, `429`, and `5xx` | — |
| Ingest job | SQS redelivery (max 3) | Worker deletes and re-inserts the document's chunks in one transaction; a `READY` document is skipped |
| Generate job | SQS redelivery (max 3) | A quiz not in `GENERATING` is skipped; questions are written in one transaction with the status change |
| Attempt submission | Client may retry | `Idempotency-Key` header stored in Redis returns the original result |
| Upload confirmation | Client may retry | Unique `s3_key` on `documents` prevents duplicate rows |

---

## 21. Observability

- Structured JSON logs with `traceId`, `userId` (pseudonymous subject), `documentId`/`quizId`, event name, duration, result.
- Key metrics: ingest duration, generation duration, LLM token usage and cost per quiz, validation rejection rate, queue depth, DLQ size, API latency and error rate.
- Health endpoints: Spring Boot Actuator `/actuator/health` (liveness and readiness).
- Free tier: CloudWatch Logs and basic alarms on DLQ depth. Production: add dashboards and OpenTelemetry tracing when justified.

---

## 22. Testing Architecture

| Level | Scope | Tools (Proposed) |
|---|---|---|
| Unit | Scoring, MCQ validator, chunker, ownership rules | JUnit 5, AssertJ |
| Integration | Repositories and pgvector queries, SQS and S3 adapters | Testcontainers (PostgreSQL + pgvector, LocalStack) |
| Contract | API DTOs never expose `correctIndex` before submission | Spring MockMvc / WebTestClient |
| AI evaluation | Generated MCQ quality on a fixed sample document set | Offline evaluation script with stored fixtures |
| Frontend | Components and pages | Vitest + Testing Library; Playwright for upload → quiz → results |

LLM and embedding providers are mocked in unit and integration tests; real provider calls run only in a manual or scheduled evaluation job.

---

## 23. Deployment Topology

### 23.1 Free-tier setup (MVP / demo)

```mermaid
flowchart LR
    user(["Browser"]) --> vercel["Vercel Hobby<br/>Next.js"]
    vercel -->|HTTPS| eip["Elastic IP"]
    subgraph EC2["Single EC2 instance (Docker Compose)"]
        caddy["Caddy / Nginx<br/>Let's Encrypt TLS"]
        app["Spring Boot<br/>api + worker profiles"]
        pg[("Postgres + pgvector<br/>container")]
    end
    eip --> caddy --> app --> pg
    app --> s3[("S3")]
    app --> sqs[["SQS"]]
    app --> redis[("Upstash Redis<br/>free plan")]
```

### 23.2 Production setup

```mermaid
flowchart LR
    user(["Browser"]) --> vercel["Vercel Pro<br/>Next.js"]
    vercel -->|HTTPS| alb["Application Load Balancer<br/>ACM certificate"]
    subgraph VPC
        alb --> api["ECS Fargate<br/>api service"]
        worker["ECS Fargate<br/>worker service"]
        rds[("RDS PostgreSQL + pgvector<br/>Multi-AZ")]
    end
    api --> rds
    worker --> rds
    api --> sqs[["SQS + DLQ"]]
    sqs --> worker
    api --> s3[("S3")]
    worker --> s3
    api --> redis[("Upstash Redis<br/>pay-as-you-go")]
    worker --> redis
```

| Component | Free-tier (MVP) | Production |
|---|---|---|
| Frontend | Vercel Hobby | Vercel Pro |
| Backend | One EC2 instance, Docker Compose | ECS Fargate + ALB, separate api and worker services |
| Database | Postgres + pgvector container on the same EC2, or Neon / Supabase free tier | RDS PostgreSQL + pgvector, Multi-AZ |
| File storage | S3 | S3 |
| Jobs | SQS (or Redis queue) | SQS + dead-letter queues |
| Redis | Upstash free plan | Upstash pay-as-you-go |
| HTTPS | Caddy / Nginx + Let's Encrypt, Elastic IP | ALB + ACM certificate |
| Estimated cost | Within AWS Free plan credits; a few USD for LLM API | USD 30–60+ per month (Assumption) |

Free-tier constraints:

- Avoid ALB, NAT Gateway, and RDS in the free setup; they consume credits fastest.
- The AWS Free plan (up to USD 200 credits, up to 6 months) closes the account when it ends. Decide before then whether to upgrade to a paid plan or migrate (Open Question).

### 23.3 Infrastructure as Code

- Terraform modules in `infra/modules/` (vpc, ec2, ecs, rds, s3, sqs, iam, ecr) are composed per environment in `infra/envs/dev` and `infra/envs/prod`.
- Vercel and Upstash resources are managed with their Terraform providers.
- Terraform state is stored in a versioned, encrypted S3 bucket with state locking (remote backend).
- Standard workflow: `terraform init` → `terraform plan` → `terraform apply`; `terraform destroy` tears down test environments.

### 23.4 CI/CD pipeline

```mermaid
flowchart LR
    pr["Pull request"] --> ci["GitHub Actions<br/>build, lint, test"]
    ci --> merge["Merge to main"]
    merge --> img["Build Docker image<br/>push to ECR"]
    img --> deploy["Deploy to EC2<br/>or ECS service"]
    merge --> vercel["Vercel auto-deploys<br/>frontend"]
```

1. Pull requests run backend build and tests, frontend lint, typecheck, and tests, and `terraform plan` for changed infrastructure.
2. A merge to `main` builds the backend Docker image and pushes it to ECR.
3. The new image is deployed to EC2 (free tier) or the ECS services (production).
4. Vercel deploys the frontend from GitHub automatically.

---

## 24. Scalability and Reliability

- The API is stateless; it scales horizontally behind the ALB in production.
- Workers scale on SQS queue depth independently of the API.
- HNSW index keeps vector search fast as chunk counts grow; searches are always filtered by `document_id`.
- Embedding calls are batched to reduce latency and per-request overhead.
- Single-EC2 free setup has no redundancy; acceptable for MVP/demo only (Assumption).
- Production database backups: RDS automated backups and point-in-time recovery.

---

## 25. Security and Cost Controls

### Security (Proposed)

- Never return `correct_index` or explanations in any response before the attempt is submitted.
- Validate the JWT on every request; users can access only their own documents, quizzes, and attempts.
- Keep the S3 bucket private with Block Public Access; use presigned URLs only, with short expiry.
- Enforce upload type allow-list (PDF, DOCX, TXT/MD) and size limit; verify after upload with `HeadObject`.
- Bound text extraction (max characters, parse timeout) to resist decompression bombs and oversized documents.
- Treat document content as data in prompts; validate every LLM output against the schema to limit prompt-injection effects.
- Protect the AWS root user with MFA; use least-privilege IAM roles per service.
- Configure CORS to allow only the frontend origin.

### Cost control (Proposed)

- AWS Budgets alert at USD 1–5.
- Daily per-user quiz generation limit through Upstash Redis.
- Store generated MCQs and reuse them instead of regenerating.
- Use a small, low-cost LLM model for MCQ generation; cap input chunks and output tokens per request.
- Run `terraform destroy` on test environments when finished.

---

## 26. Technical Trade-offs

| Decision | Chosen (Proposed) | Alternative | Reason |
|---|---|---|---|
| Vector store | pgvector in PostgreSQL | Dedicated vector DB (Pinecone, Qdrant) | One database, transactional consistency, lower cost and simpler ops |
| Job processing | SQS | Redis queue, synchronous calls | Managed retries and DLQ; Redis queue is acceptable for the free tier but loses durability guarantees |
| Backend shape | Modular monolith, two profiles | Microservices | Small team and early stage; profiles allow splitting api and worker later |
| Upload path | Direct-to-S3 presigned URL | Upload through API | Keeps large files off the API server; requires post-upload verification |
| RAG framework | Spring AI | LangChain4j | Native Spring integration; LangChain4j stays an option if features are missing |
| Scoring location | Server only | Client-side | Prevents answer leakage and score tampering |

---

## 27. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| LLM produces wrong or ambiguous questions | Poor learning quality | Schema validation, source chunk citation, evaluation set, user reporting (future) |
| LLM / embedding cost spikes | Budget exhaustion | Rate limits, small models, token caps, budget alerts |
| Free-plan account closure | Service outage, data loss | Decide upgrade/migration path before credits end; keep Terraform and backups |
| Single EC2 failure (free tier) | Downtime | Accept for MVP; move to ECS + RDS for production |
| Malicious uploads | Resource exhaustion, parser exploits | Size/type limits, parse timeouts, up-to-date Tika/PDFBox |
| Answer leakage through API | Cheating | Separate DTOs, contract tests |
| Changing embedding model | Full re-index required | Store model name per document (future), plan re-embedding job |

---

## 28. Architectural Decision References

| ADR | Decision | Status |
|---|---|---|
| [ADR-0001](ADR/0001-git-submodule-repository-structure.md) | Parent repository with Git submodules | Accepted |
| [ADR-0002](ADR/0002-postgresql-pgvector-single-store.md) | PostgreSQL + pgvector as the single data and vector store | Proposed |
| [ADR-0003](ADR/0003-sqs-async-processing.md) | AWS SQS for asynchronous ingest and MCQ generation | Proposed |

ADRs still to write when the decisions are made:

- Identity provider (Auth.js / Clerk / Cognito) — OQ-1.
- LLM and embedding providers — OQ-2, OQ-3.
- Free-tier single EC2 first, then ECS Fargate + RDS for production.

---

## 29. Open Questions

| # | Question |
|---|---|
| OQ-1 | Which identity provider: Auth.js, Clerk, or AWS Cognito? |
| OQ-2 | Which LLM provider and model for MCQ generation? |
| OQ-3 | Which embedding model (fixes the vector dimension)? |
| OQ-4 | Free-tier database: Postgres container on EC2, Neon, or Supabase? |
| OQ-5 | Use Spring AI `PgVectorStore` or a custom `chunks` table queried through JDBC? |
| OQ-6 | Upgrade or migrate before the AWS Free plan ends? |
| OQ-7 | Maximum upload size and supported file types for MVP? |
| OQ-8 | Can users delete documents, and should deletion remove quizzes and attempt history? |

---

## 30. Implementation Roadmap

Build a working local MVP first, then move it to the cloud.

- [ ] Run Postgres + pgvector and Redis locally with Docker Compose.
- [ ] Build the document upload and ingest pipeline in Spring Boot.
- [ ] Build the MCQ generation endpoint with JSON validation.
- [ ] Build the answer submission and scoring endpoint.
- [ ] Build the upload, quiz, and results pages in Next.js.
- [ ] Provision AWS free-tier infrastructure (EC2, S3, SQS, IAM) with Terraform.
- [ ] Set up the GitHub Actions CI/CD pipeline.
- [ ] Enable AWS Budgets alerts and root-user MFA.
