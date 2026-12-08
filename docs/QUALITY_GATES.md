# Quizora AI — Quality Gates

| Field | Value |
|---|---|
| Document | `docs/QUALITY_GATES.md` |
| Author | ChamathDilshanC |
| Created | 2026-12-09 |
| Last Modified | 2026-12-09 |
| Status | No automated checks implemented; all gates below are **Proposed** |

This document lists the checks that must pass before a pull request is merged. It distinguishes what exists today from what is planned. Never report a planned check as passed.

---

## 1. Current state (implemented)

| Repository | CI workflows | Automated checks |
|---|---|---|
| `quizora-ai` | None | None |
| `quizora-frontend` | None | None |
| `quizora-backend` | None | None |
| `quizora-infra` | None | None |

Until CI exists, contributors run the manual checks in Section 2 and report the results in the PR.

## 2. Manual checks available now

| Check | Command / method | Applies to |
|---|---|---|
| Whitespace errors | `git diff --check` | All repositories |
| Staged diff review | `git diff --cached` | All repositories |
| Relative Markdown links resolve | Manual review or a link-check script | Documentation changes |
| Mermaid diagrams render | GitHub preview of the changed Markdown | Documentation changes |
| No secrets in diff | Manual review of the staged diff | All repositories |
| Author identity | `git log -1 --format='%an <%ae>'` | All commits |

## 3. Proposed automated gates

### Frontend (`quizora-frontend`)

| Gate | Tool | Blocking |
|---|---|---|
| Format | Prettier (`--check`) | Yes |
| Lint | ESLint | Yes |
| Type check | `tsc --noEmit` | Yes |
| Unit / component tests | Vitest + Testing Library | Yes |
| Build | `next build` | Yes |
| E2E (upload → quiz → results) | Playwright | Yes, once stable |
| Accessibility | axe-core in Playwright | Yes for new pages |
| Performance | Lighthouse CI | Advisory |

### Backend (`quizora-backend`)

| Gate | Tool | Blocking |
|---|---|---|
| Format | Spotless (formatter TBD) | Yes |
| Static analysis | Compiler warnings, SpotBugs or PMD (TBD) | Yes |
| Unit tests | JUnit 5 + AssertJ | Yes |
| Integration tests | Testcontainers (PostgreSQL + pgvector, LocalStack) | Yes |
| Answer-secrecy contract test | MockMvc/WebTestClient: no `correctIndex`/explanation before submission | Yes |
| Build + container image | Maven/Gradle build, Docker build | Yes |
| Dockerfile lint | Hadolint | Advisory |
| Container scan | Trivy | Yes for HIGH/CRITICAL |

### Infrastructure (`quizora-infra`)

| Gate | Tool | Blocking |
|---|---|---|
| Format | `terraform fmt -check` | Yes |
| Validate | `terraform validate` | Yes |
| Plan | `terraform plan` per changed environment, summary in PR | Yes |
| Lint | TFLint | Advisory at first |
| Security policy | Checkov | Advisory at first |

### All repositories

| Gate | Tool | Blocking |
|---|---|---|
| Secret scanning | Gitleaks | Yes |
| Dependency vulnerabilities | OSV-Scanner or Dependabot alerts | Yes for HIGH/CRITICAL |
| Markdown lint | markdownlint | Advisory |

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
