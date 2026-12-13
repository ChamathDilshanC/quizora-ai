# Quizora AI — Coding Standards

| Field | Value |
|---|---|
| Document | `docs/CODING_STANDARDS.md` |
| Author | ChamathDilshanC |
| Created | 2026-12-09 |
| Last Modified | 2026-12-13 |
| Status | Enforced in the backend (compiler warnings, palantir-java-format) and infra (`terraform fmt`, TFLint); frontend (`tsc` strict, ESLint, Prettier) checked locally with `npm run check` |

Canonical policy: [AGENTS.md](../AGENTS.md). This document gives the language-specific details. Formatter and linter configurations, once added, override style preferences written here.

---

## 1. File headers

Every new, substantial, human-maintained source file starts with a header. Use the actual date (`YYYY-MM-DD`); for a new file, last modified equals created. Update last modified only on substantive changes.

**TypeScript / TSX**

```typescript
/**
 * @file option-list.tsx
 * @description Renders the four answer options of a quiz question as an accessible radio group.
 *
 * @author ChamathDilshanC
 * @created YYYY-MM-DD
 * @lastModified YYYY-MM-DD
 * @module components/quiz
 */
```

**Java**

```java
/**
 * Validates LLM-generated multiple-choice questions before they are stored.
 *
 * <p>Module: quiz (domain layer).
 *
 * @author ChamathDilshanC
 * @since YYYY-MM-DD (created)
 * Last modified: YYYY-MM-DD
 */
public final class McqValidator { ... }
```

**Terraform**

```hcl
# Module: s3
# Purpose: Private upload bucket with encryption and Block Public Access.
# Author: ChamathDilshanC
# Created: YYYY-MM-DD
# Last Modified: YYYY-MM-DD
```

Skip headers in generated files, lockfiles, JSON, minified files, binaries, and trivial files. Never add licence or copyright lines unless a licence exists.

## 2. Function and class documentation

| Language | Standard | Required tags |
|---|---|---|
| TypeScript | TSDoc | `@param`, `@returns`, `@throws` (real exceptions only), `@example` when useful |
| Java | Javadoc | `@param`, `@return`, `@throws` |
| Terraform | `description` attributes | Every variable and output |

Document: purpose, inputs, outputs, failures, side effects, authorization requirements, transaction boundaries, idempotency, and concurrency notes where relevant. Skip trivial getters and setters.

Example (Java service method):

```java
/**
 * Scores a submitted attempt and stores it with its answers.
 *
 * <p>Runs in one transaction. Only the quiz owner may submit. Repeated calls with the
 * same idempotency key return the original attempt.
 *
 * @param quizId the quiz being answered
 * @param userId the authenticated user's subject ID
 * @param answers selected option index per question ID; missing answers count as incorrect
 * @return the stored attempt with score, correct answers, and explanations
 * @throws QuizNotFoundException if the quiz does not exist or is not owned by the user
 */
```

React components and hooks: describe purpose, visible behaviour, props, state (controlled/uncontrolled), side effects, accessibility behaviour, and give an example for reusable components.

## 3. Comments

- Explain *why*: business rules, security-sensitive logic, retries, transactions, provider limitations, workarounds.
- No commented-out code, no decorative separators, no narration of obvious code.
- `TODO(#<issue>)` only with real issue numbers.

## 4. Naming

| Item | TypeScript | Java | Terraform / SQL |
|---|---|---|---|
| Files | `kebab-case.ts(x)` | `PascalCase.java` | `snake_case.tf` |
| Components / classes | `PascalCase` | `PascalCase` | — |
| Functions / methods | `camelCase` verbs | `camelCase` verbs | — |
| Variables | `camelCase` | `camelCase` | `snake_case` |
| Constants | `UPPER_SNAKE_CASE` | `UPPER_SNAKE_CASE` | — |
| Booleans | `isReady`, `hasAnswered` | `isReady()` | `enable_*` |
| DB tables / columns | — | — | `snake_case`, plural tables |
| Env variables | `UPPER_SNAKE_CASE` | `UPPER_SNAKE_CASE` | `UPPER_SNAKE_CASE` |
| API paths | — | `/api/v1/kebab-case` plural nouns | — |
| JSON fields | `camelCase` | `camelCase` | — |

## 5. Formatting

- Frontend: Prettier (`printWidth` 120, double quotes) + ESLint (`eslint-config-next` core-web-vitals and TypeScript), TypeScript `strict: true`. Generated TailGrids components are excluded from Prettier and are not hand-edited.
- Backend: a single formatter (Spotless with Google Java Format or Palantir — Open Question) enforced in CI.
- Infra: `terraform fmt`.
- Line endings LF (enforced by `.gitattributes`). No repository-wide reformatting inside unrelated PRs.

## 6. Error handling

- Backend: typed exceptions per category (validation, not found, forbidden, rate limited, provider failure); one `@RestControllerAdvice` maps them to RFC 9457 Problem Details with `traceId`. No stack traces in responses.
- Frontend: the API client converts Problem Details into typed errors; pages render `ErrorState` with a retry action. No silent `catch {}`.
- Retries only for idempotent operations, bounded, with backoff and jitter.

## 7. Architectural boundaries

- Frontend: components → hooks → `lib/api` client. Components never call `fetch` directly.
- Backend: controller/listener → service → domain → repository/adapter. No business logic in controllers or repositories. Feature modules do not reach into each other's internals.
- Never return JPA entities from controllers; use DTOs. The unsubmitted-quiz DTO has no answer fields.
- Infra: environments compose modules; modules do not reference environments.

## 8. Clean code

SOLID, DRY, KISS, YAGNI. Small focused functions, early returns, no deep nesting, named constants for limits (upload size, question counts, retry counts). No abstractions, interfaces, or factories until there is a second real use.

## 9. Logging

- Backend: SLF4J with structured JSON output in deployed environments. Levels: DEBUG (local only), INFO (state changes such as `document.ready`), WARN (recoverable), ERROR (failed operations).
- Include `traceId`, `userId` (subject), entity IDs, durations.
- Never log tokens, API keys, authorization headers, document text, prompts, or full LLM responses.
- Frontend: no `console.log` in committed code.

## 10. Testing conventions

- Test names describe behaviour: `scoresUnansweredQuestionsAsIncorrect`, `rejects files larger than the limit`.
- Arrange–Act–Assert. Deterministic fixtures. Mock AI providers.
- Details and commands: [QUALITY_GATES.md](QUALITY_GATES.md).

## 11. Security in code

- Validate all input at the boundary (Bean Validation on the backend; small typed validators in `src/lib` on the frontend, such as the upload and quiz-form checks).
- Parameterized queries only.
- Check ownership in services for every user-data access.
- No secrets in code, tests, or fixtures.
