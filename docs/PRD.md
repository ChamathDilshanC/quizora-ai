# Quizora AI — Product Requirements Document

| Field | Value |
|---|---|
| Document | `docs/PRD.md` |
| Author | ChamathDilshanC |
| Created | 2026-12-09 |
| Last Modified | 2026-12-13 |
| Status | MVP requirements implemented in the API and the web app; verified locally; nothing deployed |

Status labels (Implemented, Verified, Proposed, Assumption, Open Question) follow the legend in [docs/README.md](README.md).

---

## 1. Executive summary

Quizora AI is a web application that turns a learner's own study material into practice quizzes. A user uploads PDFs, Word documents, or notes; the system indexes them and uses Retrieval-Augmented Generation (RAG) with a large language model to write multiple-choice questions grounded in that material. Answers are scored on the server, and every question comes with an explanation and the source passage it was drawn from.

## 2. Problem statement

Students and self-learners have lecture notes, papers, and handouts but few ways to test themselves on that exact material. Writing practice questions by hand is slow. Generic AI chat tools can produce questions, but they are not tied to the learner's documents, do not cite sources, do not keep score, and do not keep a history of progress.

## 3. Product vision

Any document a learner studies from can become a trustworthy, source-cited quiz in under a minute, with progress tracked over time.

## 4. Target users and personas

| Persona | Description | Primary need |
|---|---|---|
| University student (primary) | Studies from lecture slides, PDFs, and notes before exams | Fast self-testing on exactly what will be examined |
| Self-learner / professional | Reads technical documents or certification material | Check understanding and retention of long documents |
| Teacher / tutor (Assumption, later phase) | Prepares practice material for students | Generate question sets from course material |

Primary users are unconfirmed by research; personas are working assumptions.

## 5. Goals and non-goals

### Goals

| ID | Goal |
|---|---|
| G-1 | Generate relevant, answerable MCQs grounded in the user's uploaded document. |
| G-2 | Score attempts reliably on the server, with no way for the client to see answers early. |
| G-3 | Explain every answer and cite the source passage. |
| G-4 | Keep a per-user history of attempts and scores. |
| G-5 | Run within a small budget (AWS free-tier credits plus low LLM spend) for the MVP. |

### Non-goals (MVP)

- Question types other than single-answer MCQ (true/false, short answer, essays).
- Sharing quizzes between users, classrooms, or leaderboards.
- Native mobile apps.
- OCR of scanned image-only PDFs.
- Multiple languages in the UI (Open Question for later).
- Payments or subscriptions.

## 6. Existing and planned capabilities

| Capability | Status |
|---|---|
| Document upload and indexing | Implemented (API and UI) |
| Quiz generation (whole document or topic) | Implemented (API and UI); real-model quality not evaluated |
| Taking a quiz and server-side scoring | Implemented (API and UI) |
| Explanations with source passages | Implemented (API and UI) |
| Attempt history | Implemented (API and UI) |
| Authentication | Implemented for Amazon Cognito (API and web sign-in); verified with the local mock sign-in, not against a real user pool |

The web app (`quizora-frontend`) covers every MVP flow and was checked end to end in a browser against the local stack on 2026-12-13. Nothing is deployed.

## 7. MVP scope

The MVP includes FR-001 to FR-015 with priority **Must**. It runs on the free-tier deployment described in [ARCHITECTURE.md](ARCHITECTURE.md) (Deployment Topology).

## 8. Functional requirements

Priority uses MoSCoW: **Must**, **Should**, **Could**, **Won't (this phase)**.

| ID | Requirement | Priority | Status |
|---|---|---|---|
| FR-001 | Users can sign in through the chosen identity provider; all features require sign-in. | Must | Implemented (API and UI); verified with the local mock sign-in only |
| FR-002 | Users can upload a PDF, DOCX, TXT, or Markdown file up to the configured size limit. | Must | Implemented (API and UI) |
| FR-003 | The system rejects files with unsupported types or over the size limit with a clear message. | Must | Implemented (API and UI) |
| FR-004 | The system extracts text, splits it into chunks, embeds them, and stores them for search. | Must | Implemented (API and UI) |
| FR-005 | Users see each document's processing status (`UPLOADED`, `PROCESSING`, `READY`, `FAILED`) and progress. | Must | Implemented (API and UI) |
| FR-006 | Users can list their documents. | Must | Implemented (API and UI) |
| FR-007 | Users can request a quiz for a `READY` document, choosing question count and difficulty (easy, medium, hard). | Must | Implemented (API and UI) |
| FR-008 | Users can optionally give a topic; questions then come from the most relevant passages. | Must | Implemented (API and UI) |
| FR-009 | Each generated question has exactly four options, one correct answer, an explanation, and a source passage reference. | Must | Implemented (API and UI) |
| FR-010 | Generated questions that fail validation are discarded and never shown. | Must | Implemented (API) |
| FR-011 | While taking a quiz, the client receives only question text and options. | Must | Implemented (API and UI) |
| FR-012 | Users submit answers and receive a score calculated on the server. | Must | Implemented (API and UI) |
| FR-013 | After submission, users see correct answers, explanations, and source passages. | Must | Implemented (API and UI) |
| FR-014 | Users can view a history of their attempts with scores and dates, and open any past attempt. | Must | Implemented (API and UI) |
| FR-015 | Each user has a daily limit on quiz generations. | Must | Implemented (API and UI) |
| FR-016 | Users can retake an existing quiz; each retake is a new attempt. | Should | Implemented (API and UI) |
| FR-017 | Users can retry processing or generation after a `FAILED` status. | Should | Implemented (API and UI) |
| FR-018 | Users can delete a document and its derived data. | Could | Open Question (OQ-8 in architecture) |
| FR-019 | Users can report a poor-quality question. | Could | Proposed |
| FR-020 | Users can share quizzes with other users. | Won't (this phase) | — |

## 9. User stories and acceptance criteria

### US-1 Upload a document (FR-002 – FR-006)

*As a learner, I want to upload my lecture notes so that I can generate quizzes from them.*

- **AC-1.1** Given a signed-in user and a PDF under the size limit, when they upload it, then the document appears in their list with status `UPLOADED` or `PROCESSING`.
- **AC-1.2** Given an unsupported file type or an oversize file, when they try to upload it, then the upload is rejected before processing with a message naming the reason.
- **AC-1.3** Given a document being processed, when the user views it, then progress updates until the status becomes `READY` or `FAILED`.
- **AC-1.4** Given a document owned by another user, when a user requests it by ID, then the API returns `404`.

### US-2 Generate a quiz (FR-007 – FR-010, FR-015)

*As a learner, I want a quiz on my document at a chosen difficulty so that I can test myself.*

- **AC-2.1** Given a `READY` document, when the user requests 10 medium questions, then a quiz is created and becomes `READY` with up to 10 valid questions.
- **AC-2.2** Every stored question has 4 distinct options, a correct index between 0 and 3, a non-empty explanation, and a source chunk belonging to the same document.
- **AC-2.3** Given a topic, when the quiz is generated, then its questions cite passages retrieved for that topic.
- **AC-2.4** Given a document that is not `READY`, when the user requests a quiz, then the request is rejected with a clear message.
- **AC-2.5** Given a user who reached the daily limit, when they request another quiz, then the API returns `429` and the UI explains when the limit resets.

### US-3 Take a quiz and see results (FR-011 – FR-013)

*As a learner, I want to answer questions and see my score with explanations so that I learn from mistakes.*

- **AC-3.1** The quiz API response contains no correct answers and no explanations.
- **AC-3.2** Given submitted answers, when the server scores them, then the score equals the number of answers matching the stored correct index.
- **AC-3.3** Unanswered questions count as incorrect.
- **AC-3.4** After submission, the results show each question, the user's answer, the correct answer, the explanation, and the source passage.
- **AC-3.5** Submitting the same attempt twice (same idempotency key) does not create a duplicate attempt.

### US-4 Review history (FR-014, FR-016)

*As a learner, I want to see my past attempts so that I can track progress.*

- **AC-4.1** The history lists the user's attempts, newest first, with quiz, document, score, total, and date.
- **AC-4.2** Opening an attempt shows the same detail as the original results page.
- **AC-4.3** Users never see other users' attempts.

## 10. Roles and permission boundaries

| Role | Permissions |
|---|---|
| Learner (signed-in user) | Create, read (and later delete) only their own documents, quizzes, and attempts. |
| Anonymous visitor | Landing and sign-in pages only. |
| Administrator | None in MVP (Open Question for operations). |

## 11. User workflows

```mermaid
flowchart LR
    signin["Sign in"] --> upload["Upload document"]
    upload --> wait["Wait for READY"]
    wait --> gen["Choose count, difficulty, topic"]
    gen --> take["Take quiz"]
    take --> results["Results with explanations and sources"]
    results --> history["History"]
    history --> take
```

## 12. Edge cases

- Password-protected, corrupt, or image-only PDFs → `FAILED` with a readable reason.
- Very short documents → fewer questions than requested; the quiz shows the real count.
- Very long documents → sampling spreads questions across the whole document.
- A topic with no relevant passages → clear message suggesting a broader topic.
- LLM returns invalid JSON or too few valid questions → one follow-up request, then save what is valid or mark `FAILED`.
- The user leaves mid-quiz → no attempt is stored until submission (Assumption).
- Network failure during submission → safe retry through the idempotency key.

## 13. Non-functional requirements

| ID | Requirement | Target (Proposed, not measured) |
|---|---|---|
| NFR-001 | API latency for non-AI endpoints | p95 < 500 ms |
| NFR-002 | Ingest time for a 20-page PDF | < 60 s |
| NFR-003 | Quiz generation time for 10 questions | < 45 s |
| NFR-004 | Availability (production phase) | 99.5% monthly |
| NFR-005 | Monthly AWS + AI cost in MVP | Within AWS Free plan credits plus a few USD for AI APIs |

## 14. Performance and scalability

- Heavy work (parsing, embedding, generation) runs asynchronously, so request latency stays independent of document size.
- The API is stateless and scales horizontally; workers scale on queue depth (production phase).
- Vector search is exact and limited to one document.

## 15. Accessibility requirements

- WCAG 2.2 AA as the target for all pages.
- Full keyboard operation of the quiz, including option selection and submission.
- Visible focus, accessible contrast, and correctness shown with text and icons, not only color.
- Status changes (processing progress, score) announced to screen readers.
- Reduced-motion support.

## 16. Security and privacy requirements

- Correct answers and explanations never reach the client before submission.
- Users can access only their own data.
- Uploaded files are stored privately and accessed through short-lived presigned URLs.
- Secrets are never in source control or the browser.
- Uploaded document text is sent to third-party AI providers; users must be told this in the product (privacy notice — Open Question on exact wording and retention).
- Rate limits cap AI usage per user.

## 17. Dependencies

Amazon Cognito; AWS (S3, SQS, compute, database, Bedrock); a Redis service for production; Vercel; GitHub and GitHub Actions.

## 18. Constraints

- Budget: AWS Free plan (up to USD 200 credits, up to 6 months) for the MVP.
- Single maintainer.
- Stack decisions: Next.js frontend, Spring Boot backend, PostgreSQL + pgvector, Terraform.

## 19. Risks

| Risk | Mitigation |
|---|---|
| Incorrect or ambiguous generated questions | Validation, source citations, evaluation set, report-a-question (FR-019) |
| AI cost overruns | Daily limits, small models, token caps, budget alerts |
| AWS Free plan ends | Decide upgrade or migration path early |
| Privacy concerns about sending documents to AI providers | Clear notice; choose providers with suitable data-use terms |

## 20. Assumptions

- Learners upload text-based documents (not scans).
- English-language documents for the MVP.
- No local `users` table is needed; the identity provider's subject ID is the user key.

## 21. Open questions

- Document deletion behaviour and data retention period?
- Privacy notice wording and AI-provider data-use terms?
- Are the default limits right (20 uploads and 10 quiz generations per user per day)?

Decided: Amazon Cognito ([ADR-0005](ADR/0005-cognito-authentication.md)); Claude Haiku 5.5 and Titan embeddings ([ADR-0004](ADR/0004-bedrock-claude-and-titan.md)); 20 MB uploads of PDF, DOCX, TXT or Markdown.

## 22. Success indicators (targets, not measured)

| Indicator | Target |
|---|---|
| Share of uploads that reach `READY` | ≥ 95% for supported files |
| Share of generated questions passing validation | ≥ 90% |
| Questions reported as poor quality | < 5% |
| Users who take a second quiz within 7 days | Tracked after launch |

## 23. Phased roadmap

| Phase | Scope | Status |
|---|---|---|
| 0 — Foundations | Repositories, governance, documentation, architecture | Done |
| 1 — Local MVP | Docker Compose; upload and ingest; MCQ generation with validation; scoring; upload, quiz, results pages | Done (backend and web app, verified locally) |
| 2 — Cloud MVP | Terraform `dev` environment; GitHub Actions CI/CD; AWS Budgets and MFA | Code done; not applied or deployed |
| 3 — Hardening | History polish, retries (FR-016/017), question reporting, evaluation set, observability | Retakes and retries done (FR-016/017); the rest Proposed |
| 4 — Production | ECS Fargate + RDS, separate worker service, production monitoring | Terraform written; not applied |
