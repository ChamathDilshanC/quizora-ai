# ADR-0004: Claude and Titan on Amazon Bedrock, without Spring AI

| Field | Value |
|---|---|
| Status | **Accepted** |
| Date | 2026-12-09 |
| Deciders | ChamathDilshanC |
| Implementation | Implemented in `quizora-backend`; not yet run against real models |

## Context

The application needs two model calls: embed text, and write validated multiple-choice questions. It runs on AWS with a small budget, and should not hold long-lived API keys.

## Decision

- Generation: **Claude Haiku 5.5** through the global inference profile on Bedrock, called with the official Anthropic Java SDK (Bedrock backend), with JSON-schema structured output.
- Embeddings: **Amazon Titan Text Embeddings V2** (1024 dimensions) with the AWS SDK, in region.
- The application defines its own two interfaces (`QuestionGenerator`, `EmbeddingClient`) and an offline stub. Spring AI is not used.

## Alternatives considered

| Alternative | Trade-off |
|---|---|
| Spring AI | Ready-made abstractions, but an extra layer over two small calls, with model options appearing later than in the vendor SDKs. |
| Anthropic API directly or OpenAI | Needs API keys to store and rotate; a second billing relationship. |
| Larger Claude model | Likely better questions at several times the cost. Revisit with evaluation results. |
| Regional inference profile | Keeps processing in one geography; less capacity and not available for every model and region. |

## Consequences

- Access is controlled by IAM only; the policy needs three statements for global inference.
- Document passages may be processed outside `ap-south-1`.
- Supporting another provider means writing another implementation of the two interfaces; none exists today.
- The account must have model access enabled before first use.
