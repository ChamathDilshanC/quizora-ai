# Quizora AI — Quality Gates

| Field | Value |
|---|---|
| Document | `docs/QUALITY_GATES.md` |
| Author | ChamathDilshanC |
| Created | 2026-12-09 |
| Last Modified | 2026-12-13 |
| Status | Backend, infrastructure and frontend gates **implemented** in CI; frontend E2E, accessibility and performance gates **Proposed** |

This document lists the checks that must pass before a pull request is merged. It distinguishes what exists today from what is planned. Never report a planned check as passed.

---

## 1. Current state (implemented)

| Repository | CI | Blocking checks |
|---|---|---|
| `quizora-ai` | None | Manual checks below |
| `quizora-frontend` | `.github/workflows/ci.yml` | `npm ci`, ESLint, type check (`next typegen && tsc --noEmit`), Prettier check, Vitest unit and component tests, `next build`, gitleaks |
| `quizora-backend` | `.github/workflows/ci.yml` | `mvnw verify` (compiler warnings as errors, format check, unit and Testcontainers integration tests), image build, Trivy (HIGH/CRITICAL with a fix), gitleaks |
| `quizora-infra` | `.github/workflows/ci.yml` | `terraform fmt -check`, `validate`, TFLint, Checkov, ShellCheck, gitleaks |

`terraform plan` is not run in CI (no AWS credentials there); run it locally and summarize it in the pull request. A GitGuardian check also reports on pull requests.

The answer-secrecy contract test is part of the backend integration tests and must stay.

## 2. Manual checks

| Check | Command / method | Applies to |
|---|---|---|
| Whitespace errors | `git diff --check` | All repositories |
| Staged diff review | `git diff --cached` | All repositories |
| Relative Markdown links resolve | Manual review or a link-check script | Documentation changes |
| Mermaid diagrams render | GitHub preview of the changed Markdown | Documentation changes |
| No secrets in diff | Manual review of the staged diff | All repositories |
| Author identity | `git log -1 --format='%an <%ae>'` | All commits |
| End-to-end smoke test | `python local/smoke_test.py` | Backend behaviour changes |
| Browser walkthrough | Local stack + `npm run dev`: sign in, upload, generate, answer, results, history, sign out | Frontend behaviour changes |

## 3. Proposed gates

### Frontend (`quizora-frontend`)

Format, lint, type check, unit and component tests, build and secret scan are implemented (see §1). Still proposed:

| Gate | Tool | Blocking |
|---|---|---|
| E2E (upload → quiz → results) | Playwright | Yes, once stable |
| Accessibility | axe-core in Playwright | Yes for new pages |
| Performance | Lighthouse CI | Advisory |

### Not yet in place anywhere

Coverage measurement, question-quality evaluation, load testing, Dockerfile lint, Markdown lint.

## 4. Thresholds (Proposed)

- Coverage: set from the first measured baseline; critical logic (scoring, MCQ validation, ownership checks) targets ≥ 90% line coverage. No global percentage is claimed until measured.
- Performance budgets: see PRD non-functional requirements; enforced only after baselines exist.
- Zero HIGH/CRITICAL vulnerabilities in shipped dependencies and images, or a documented, time-bound exception.

## 5. CI design rules

- Path filters and dependency caching; cancel superseded runs with concurrency groups.
- Pin third-party actions to commit SHAs; least-privilege `permissions:`.
- Never expose secrets to workflows triggered by untrusted pull requests.
- Deploy to AWS through GitHub OIDC role assumption, not long-lived keys.

## 6. Merge conditions

A pull request may be merged only when:

1. All blocking gates that exist in that repository pass on the latest commit.
2. Required reviews (if configured) are satisfied and there are no conflicts.
3. Documentation is synchronized (see [AGENTS.md](../AGENTS.md), documentation synchronization).
4. The PR description reports actual results, marking each check Passed, Failed, Not applicable, Not run, or Blocked.
5. Merge uses a merge commit with `--delete-branch=false`; the branch is preserved.

Introducing any gate above is a separate `ci/` or `build/` task with its own branch and PR; update this document's "Current state" table when it lands.
