# Quizora AI — AI System

| Field | Value |
|---|---|
| Document | `docs/AI_SYSTEM.md` |
| Author | ChamathDilshanC |
| Created | 2026-12-09 |
| Last Modified | 2026-12-09 |
| Status | **Implemented** in the backend; **not yet verified against real Bedrock models**; question quality unevaluated |

The RAG pipeline, models, prompting, validation, privacy, failure handling and cost of Quizora AI. System flows are in [ARCHITECTURE.md](ARCHITECTURE.md).

---

## 1. Responsibilities

| Function | Model | Backend module |
|---|---|---|
| Chunk embeddings | Titan Text Embeddings V2 | `ingestion` |
| Topic embeddings | Titan Text Embeddings V2 | `quiz` |
| Question generation with explanations | Claude Haiku 5.5 | `quiz` through `ai` |

AI never takes part in scoring.

## 2. Configuration

| Variable | Default | Meaning |
|---|---|---|
| `AI_PROVIDER` | `bedrock` | `stub` gives placeholder questions for development and tests only |
| `LLM_MODEL` | `global.anthropic.claude-haiku-5-5` | Inference profile ID |
| `LLM_EFFORT` | `medium` | `low`, `medium`, `high` |
| `LLM_MAX_TOKENS` | `16000` | Output cap, including thinking |
| `EMBEDDING_MODEL` | `amazon.titan-embed-text-v2:0` | 1024 dimensions, normalized |

- Authentication is the IAM role of the compute; there are no API keys.
- Claude is called with the official Anthropic Java SDK's Bedrock backend; Titan with the AWS SDK ([ADR-0004](ADR/0004-bedrock-claude-and-titan.md)).
- No sampling parameters (`temperature`, `top_p`, `top_k`) are sent; the model rejects non-default values.
- The embedding dimension fixes the `vector(1024)` column. Changing it needs a migration and re-embedding.

## 3. Retrieval

```mermaid
flowchart LR
    file["Uploaded file"] --> extract["Tika text extraction<br/>limits on size and time"]
    extract --> chunk["~2600-character chunks<br/>~300 overlap"]
    chunk --> embed["Titan embeddings"]
    embed --> store[("chunks (pgvector)")]
```

| Parameter | Value |
|---|---|
| Chunk size | About 2600 characters (roughly 650 tokens for English), cut at paragraph, sentence or word boundaries |
| Overlap | About 300 characters |
| Maximum extracted text | 600,000 characters per document |
| Distance | Cosine, exact search within one document |
| Passages per quiz | Between 4 and 12, following the question count |

Selection: with a topic, the nearest chunks to the topic; without one, chunks spread evenly across the document with a random offset so repeated quizzes differ.

## 4. Prompt and structured output

- System prompt: versioned resource `backend/src/main/resources/prompts/mcq-system.v1.txt`.
- User message: passages numbered from 1 in `<passage>` tags (closing tags inside documents are stripped), then the count, difficulty, optional topic and already-asked questions.
- Output is constrained with a JSON schema (`output_config.format`):

```json
{
  "questions": [
    {
      "question": "string",
      "options": ["string", "string", "string", "string"],
      "correctIndex": 0,
      "explanation": "string",
      "sourcePassage": 1
    }
  ]
}
```

The model cites a passage **number**; the backend maps it to the chunk ID, so the model cannot invent an identifier.

A prompt change is a code change: new version file and, once an evaluation set exists, an evaluation run.

## 5. Output validation

The schema constrains shape, not content. A candidate is dropped unless it has: a question (≤ 600 characters), exactly four distinct non-blank options (≤ 400), `correctIndex` 0–3, an explanation (≤ 1500), a passage number within range, and a question not already used.

If too few remain, one follow-up call asks for the missing number. Options are then shuffled by the server. No valid question → the quiz is `FAILED` with a readable reason.

## 6. Failure handling

| Outcome | Handling |
|---|---|
| Throttling, server errors, network | SDK retries, then the job is retried (at most 3 deliveries) |
| `max_tokens` stop or unreadable output | Retryable |
| `refusal` stop | Permanent: the quiz fails |
| Other `4xx` (for example no model access) | Permanent: the quiz or document fails |

## 7. Prompt injection and safety

- Documents are treated as content, never instructions, in the system prompt.
- The model has no tools and sees only the requesting user's passages.
- Output that does not pass validation is discarded; the model never decides scores.
- Residual risk: a crafted document can influence the wording of that same user's questions.

## 8. Privacy

- Document passages are sent to Amazon Bedrock. With the **global** inference profile, requests may be processed in AWS regions outside `ap-south-1`. Titan runs in region.
- Review AWS Bedrock data protection terms before storing sensitive material, and tell users their documents are processed by AI services (UI work, not done).
- Document text, prompts and model responses are not logged.

## 9. Evaluation (not implemented)

Needed before trusting question quality:

- A fixed set of sample documents.
- Validation pass rate, groundedness of the correct answer in the cited passage, distractor quality, difficulty match, latency and tokens per quiz.
- Run it before changing the model, effort, prompt or chunking.

The tests verify the request format and response handling against a local stand-in, not the model's behaviour.

## 10. Cost and latency

- At most two generation calls per quiz; embeddings once per document.
- Daily per-user limits; token usage logged per call.
- Latency targets from the PRD are unmeasured.
- Prompt caching is not used; the fixed prompt is short.

## 11. Open questions

- Acceptance thresholds for question quality.
- Whether global inference is acceptable for user data.
- Support quality for non-English documents (the prompt asks for the passages' language; untested).
