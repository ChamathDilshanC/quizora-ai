# Quizora AI

Turn your study documents into quizzes. Quizora AI reads the PDFs, Word files, and notes you upload, generates multiple-choice questions from them with Retrieval-Augmented Generation (RAG), scores your answers, and shows an explanation with the exact source passage for every question.

| Field | Value |
|---|---|
| Status | **Greenfield** — documentation and governance only, no application code yet |
| Maintainer | [@ChamathDilshanC](https://github.com/ChamathDilshanC) |
| Repository model | Parent repository with Git submodules |

## Implemented capabilities

None yet. The repositories currently contain documentation, architecture, and engineering governance.

## Planned capabilities

- Upload documents and index them in a vector database.
- Generate an MCQ quiz from a whole document or a chosen topic, with selectable question count and difficulty.
- Submit answers and get a server-calculated score.
- See an explanation and the original source passage for each question.
- Review the history of previous attempts and scores.

Details and acceptance criteria: [docs/PRD.md](docs/PRD.md).

## Technology stack (Proposed)

| Layer | Technology |
|---|---|
| Frontend | Next.js (App Router), TypeScript, Tailwind CSS, shadcn/ui — hosted on Vercel |
| Backend | Java 21, Spring Boot 3, Spring Security, Spring AI — hosted on AWS |
| Data | PostgreSQL + pgvector, AWS S3, Upstash Redis |
| Jobs | AWS SQS |
| AI | Claude (Anthropic API / Bedrock) or OpenAI for MCQs; OpenAI or Bedrock Titan embeddings |
| Infrastructure | Terraform, GitHub Actions |

## Architecture overview

```mermaid
flowchart LR
    browser(["Browser"]) --> fe["Next.js frontend<br/>(Vercel)"]
    fe -->|"REST + JWT"| api["Spring Boot API<br/>(AWS)"]
    browser -->|"presigned upload"| s3[("S3")]
    api --> pg[("PostgreSQL + pgvector")]
    api --> sqs[["SQS"]] --> worker["Worker"]
    worker --> pg
    worker --> ai["LLM + embeddings"]
    api --> redis[("Redis")]
```

The browser only talks to the backend API. Correct answers never leave the server before an attempt is submitted. Full design: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Repository structure

```text
quizora-ai/                 # this repository: docs and governance
├── AGENTS.md               # canonical engineering policy for agents and contributors
├── CLAUDE.md               # Claude Code entry point (imports AGENTS.md)
├── CONTRIBUTING.md
├── CONTRIBUTORS.md
├── docs/                   # PRD, architecture, design system, AI system, standards, ADRs
├── frontend/   → submodule  quizora-frontend  (Next.js)
├── backend/    → submodule  quizora-backend   (Spring Boot)
└── infra/      → submodule  quizora-infra     (Terraform)
```

| Submodule | Repository |
|---|---|
| `frontend/` | [ChamathDilshanC/quizora-frontend](https://github.com/ChamathDilshanC/quizora-frontend) |
| `backend/` | [ChamathDilshanC/quizora-backend](https://github.com/ChamathDilshanC/quizora-backend) |
| `infra/` | [ChamathDilshanC/quizora-infra](https://github.com/ChamathDilshanC/quizora-infra) |

## Getting started

### Prerequisites

- Git 2.13 or later (submodule support)
- Access to the four private repositories above
- Per-module toolchains (Node.js LTS, JDK 21, Docker, Terraform) — listed in each submodule README

### Clone

```bash
git clone --recurse-submodules https://github.com/ChamathDilshanC/quizora-ai.git
cd quizora-ai

# If you cloned without --recurse-submodules
git submodule update --init --recursive
```

### Development, testing, and build

No application code exists yet, so there are no install, run, test, or build commands. Each submodule README will document them when its project is scaffolded.

### Environment configuration

Planned environment variables are listed in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) (Configuration and Environment Management). Each submodule will ship an `.env.example` with safe placeholders. Never commit real credentials.

### Deployment

Not deployed. The proposed free-tier and production topologies are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) (Deployment Topology).

## Documentation

Start at the [documentation index](docs/README.md).

| Document | Purpose |
|---|---|
| [docs/PRD.md](docs/PRD.md) | Product requirements |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | System architecture |
| [docs/DESIGN_SYSTEM.md](docs/DESIGN_SYSTEM.md) | UI design system |
| [docs/AI_SYSTEM.md](docs/AI_SYSTEM.md) | RAG pipeline, prompts, evaluation, cost |
| [docs/CODING_STANDARDS.md](docs/CODING_STANDARDS.md) | Code conventions |
| [docs/QUALITY_GATES.md](docs/QUALITY_GATES.md) | Checks required before merge |
| [docs/ADR/](docs/ADR/) | Architecture decision records |

## Contributing

Read [AGENTS.md](AGENTS.md) and [CONTRIBUTING.md](CONTRIBUTING.md). Every change goes through a dedicated branch and pull request; `main` is never committed to directly, and branches are never deleted.

## License

No license has been chosen yet.
