# ADR-0001: Parent repository with Git submodules

| Field | Value |
|---|---|
| Status | **Accepted** |
| Date | 2026-12-09 |
| Deciders | ChamathDilshanC |
| Implementation | Implemented — repositories and submodules created |

## Context

Quizora AI has three independently built and deployed parts: a Next.js frontend (Vercel), a Spring Boot backend (AWS), and Terraform infrastructure. They use different toolchains, CI pipelines, and release cadences. Project-wide documentation and engineering governance must still live in one place.

## Decision

Use a parent repository, `quizora-ai`, that contains project documentation, governance (`AGENTS.md`, `CLAUDE.md`), and three Git submodules:

| Path | Repository |
|---|---|
| `frontend/` | `ChamathDilshanC/quizora-frontend` |
| `backend/` | `ChamathDilshanC/quizora-backend` |
| `infra/` | `ChamathDilshanC/quizora-infra` |

All four repositories are private and use `main` as the integration branch.

## Alternatives considered

| Alternative | Why not chosen |
|---|---|
| Single monorepo | Simpler cross-cutting changes, but mixes toolchains, permissions, and CI triggers; the owner chose separate repositories. |
| Separate repositories without a parent | No single place for shared docs and governance, and no record of which versions belong together. |
| Git subtree | Copies history into the parent; harder to keep repositories independent. |

## Consequences

- Each repository has its own branches, PRs, CI, and branch-preservation duties.
- Changes spanning repositories need coordinated PRs: merge submodule PRs first, then update the parent's submodule pointers in a separate parent PR.
- Contributors must clone with `--recurse-submodules` or run `git submodule update --init --recursive`.
- The parent pointers record a known-compatible set of component versions.
- Each submodule carries its own `AGENTS.md`/`CLAUDE.md` that links to the canonical parent policy, so agents working in a single repository still get the rules.
