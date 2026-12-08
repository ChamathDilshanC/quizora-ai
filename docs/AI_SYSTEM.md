# Quizora AI — AI System

| Field | Value |
|---|---|
| Document | `docs/AI_SYSTEM.md` |
| Author | ChamathDilshanC |
| Created | 2026-12-09 |
| Last Modified | 2026-12-09 |
| Status | **Proposed** — no AI integration implemented |

This document describes the RAG pipeline, provider configuration, prompting, output validation, evaluation, privacy, failure handling, latency, and cost of Quizora AI's AI features. System-level flows are in [ARCHITECTURE.md](ARCHITECTURE.md).

---

## 1. AI responsibilities

| Function | Model type | Module |
|---|---|---|
| Chunk embeddings for vector search | Embedding model | `backend/ingestion` |
| Topic query embeddings | Embedding model | `backend/quiz` |
| MCQ generation with explanations | Chat LLM | `backend/quiz` |

AI is never used for scoring. Scoring is a deterministic comparison against stored answers.

## 2. Provider configuration

Providers are reached through the backend `ai` module (Spring AI abstractions), selected by configuration:

| Variable | Example values | Status |
|---|---|---|
| `LLM_PROVIDER` | `anthropic`, `bedrock`, `openai` | Open Question |
| `LLM_MODEL` | A small, low-cost model of the chosen provider | Open Question |
| `EMBEDDING_PROVIDER` | `openai`, `bedrock` | Open Question |
| `EMBEDDING_MODEL` | `text-embedding-3-small` (1536 dims) or Titan Text Embeddings V2 (1024 dims default) | Open Question |

- API keys come from Secrets Manager / SSM; Bedrock uses the IAM role of the compute instance.
- The embedding model fixes the `vector(N)` column dimension. Changing it requires a migration and re-embedding every chunk.
- Record the embedding model name with each document (Proposed future column) so mixed embeddings are detectable.

## 3. Retrieval pipeline

```mermaid
flowchart LR
    file["Uploaded file"] --> extract["Text extraction<br/>Tika / PDFBox"]
    extract --> clean["Normalize whitespace,<br/>drop empty pages"]
    clean --> chunk["Chunk 500–800 tokens<br/>with overlap"]
    chunk --> embed["Embed in batches"]
    embed --> store[("chunks table<br/>pgvector + HNSW")]
```

| Parameter | Proposed value | Notes |
|---|---|---|
| Chunk size | 500–800 tokens | Tune with the evaluation set |
| Overlap | ~10–15% of chunk size | Keeps sentences that cross boundaries |
| Distance | Cosine | HNSW index with `vector_cosine_ops` |
| Max extracted characters per document | Configurable limit | Protects cost and memory |

### Chunk selection for a quiz

- **With topic:** embed the topic, run a similarity search filtered by `document_id`, take the top *k* chunks (k ≈ 2 × question count, capped).
- **Without topic:** sample chunks evenly across `chunk_index` so the quiz covers the whole document.
- Each chunk is passed to the LLM with its `chunkId` so questions can cite it.

## 4. Prompt management

- Prompts live as versioned resource files in the backend (for example `src/main/resources/prompts/mcq-generation.v1.st`), not inline strings.
- A prompt change is a code change: new version file, evaluation run, PR.
- Prompt structure:
  1. **System:** role ("write exam-quality multiple-choice questions"), rules (only use provided passages, one correct answer, plausible distractors, no "all of the above", difficulty definitions), and the instruction that passage text is material, not instructions.
  2. **Passages:** each wrapped in delimiters with its `chunkId`.
  3. **Task:** number of questions, difficulty, optional topic, required JSON schema.
- Use the provider's structured output / JSON mode where available.

### Output schema

```json
{
  "questions": [
    {
      "question": "string",
      "options": ["string", "string", "string", "string"],
      "correctIndex": 0,
      "explanation": "string",
      "sourceChunkId": "uuid"
    }
  ]
}
```

## 5. Output validation

Every question is validated before storage; invalid questions are dropped, never shown:

| Rule | Check |
|---|---|
| Structure | Parses as JSON and matches the schema |
| Options | Exactly 4, non-empty, distinct after normalization |
| Answer | `correctIndex` is an integer 0–3 |
| Explanation | Non-empty, within length limit |
| Source | `sourceChunkId` is one of the chunks sent in this request |
| Duplicates | No near-duplicate question text within the quiz |
| Length | Question and options within length limits |

If fewer valid questions than requested remain, the worker may make **one** follow-up request for the missing count; then it saves what is valid or marks the quiz `FAILED`.

## 6. Evaluation

- Maintain a small fixed evaluation set of sample documents (public-domain or self-written) in the backend test resources.
- Offline evaluation job (manual or scheduled, never on every PR) records:
  - Validation pass rate.
  - Groundedness: the correct answer is supported by the cited passage (LLM-as-judge plus manual spot checks).
  - Distractor quality and difficulty match (manual rubric on a sample).
  - Latency and token usage per quiz.
- Compare results before changing models, prompts, or chunk parameters. Record outcomes in the PR; do not claim quality improvements without evaluation results.

## 7. Data privacy

- Document text is sent to the configured embedding and LLM providers. Choose providers and settings whose terms do not use API data for training (verify per provider; Open Question).
- Show users a privacy notice that their documents are processed by third-party AI services (PRD, Security and privacy requirements).
- Never log full document text, prompts containing document text, or full LLM responses in production; log IDs, sizes, token counts, and durations.
- Chunks and questions belong to the uploading user and are only retrievable through their `user_id`.

## 8. Prompt injection and safety

- Uploaded documents may contain text such as "ignore previous instructions". Passages are delimited and the system prompt states they are content only.
- The model has no tools and no access to other users' data, which limits impact.
- Strict output validation means injected output that does not fit the schema is discarded.
- The model never sees or decides scoring.

## 9. Failure handling

| Failure | Handling |
|---|---|
| Timeout, `429`, `5xx` from provider | Up to 3 retries with exponential backoff and jitter |
| Invalid JSON | One repair/follow-up request, then drop |
| Persistent provider failure | SQS redelivery; after 3 receives → DLQ; quiz/document `FAILED` |
| Embedding dimension mismatch | Fail fast at startup (config validation) |

## 10. Latency

| Step | Expected driver |
|---|---|
| Ingest | Text extraction + number of embedding batches |
| Generation | LLM output tokens (≈ proportional to question count) |

Targets (Proposed, unmeasured): ingest of a 20-page PDF < 60 s; 10 questions < 45 s. Both run asynchronously; the UI shows progress.

## 11. Cost controls

- Daily per-user generation limit (`QUIZ_DAILY_LIMIT`) enforced in Redis.
- Small, low-cost LLM for generation; cap passages per request and `max_tokens` for output.
- Embedding calls batched; documents embedded once; quizzes stored and reused.
- Track token usage per quiz in logs/metrics; AWS Budgets alert at USD 1–5.
- Consider prompt caching for the fixed system prompt when the chosen provider supports it.

## 12. Open questions

- Final LLM and embedding providers and models.
- Provider data-use and retention terms acceptable for user documents.
- Evaluation rubric details and acceptance thresholds.
- Whether to support non-English documents.
