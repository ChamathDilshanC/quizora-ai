# Contributing to Quizora AI

| Field | Value |
|---|---|
| Maintainer | [@ChamathDilshanC](https://github.com/ChamathDilshanC) (sole listed maintainer) |
| Created | 2026-12-09 |
| Last Modified | 2026-12-09 |

The canonical rules are in [AGENTS.md](AGENTS.md) (Claude Code loads them through [CLAUDE.md](CLAUDE.md)). This guide is the practical summary for contributors. If the two ever disagree, `AGENTS.md` wins — please report the conflict.

## 1. Prerequisites

- Git 2.13+ and access to the four private repositories.
- GitHub CLI (`gh`) recommended for pull requests.
- Module toolchains, once scaffolded: Node.js LTS (frontend), JDK 21 and Docker (backend), Terraform (infra). See each submodule README.

## 2. Local setup

```bash
git clone --recurse-submodules https://github.com/ChamathDilshanC/quizora-ai.git
cd quizora-ai
git submodule update --init --recursive
```

Application setup commands will be added to the submodule READMEs when the projects are scaffolded.

## 3. Repository conventions

- `quizora-ai` holds documentation, governance, and submodule pointers only. Code lives in `frontend/`, `backend/`, and `infra/`, each its own repository.
- A change in a submodule is committed, reviewed, and merged **in that submodule's repository**. Afterwards, the parent's pointer is updated through a separate parent PR.
- Read [docs/README.md](docs/README.md) for the full documentation set.

## 4. Task classification and branches

Classify each task: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `chore`, `security`, `ci`, `build`, `hotfix`.

Create a dedicated branch from an up-to-date `main` in every repository you change:

```bash
git fetch origin
git switch main
git pull --ff-only origin main
git switch -c feat/document-upload-ingest
```

Branch names are lowercase kebab-case: `<type>/<short-description>`.

- Never commit or push directly to `main`.
- Never reuse a merged branch for a new task.

## 5. Coding standards

Follow [docs/CODING_STANDARDS.md](docs/CODING_STANDARDS.md): file headers with author and dates, TSDoc/Javadoc for public APIs, meaningful comments, clean naming, and the module boundaries in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). UI work follows [docs/DESIGN_SYSTEM.md](docs/DESIGN_SYSTEM.md).

## 6. Commit messages

```text
<type>(<optional-scope>): <concise imperative description>
```

Examples: `feat(quiz): add MCQ generation endpoint`, `fix(scoring): count unanswered questions as incorrect`, `docs(architecture): update ingest data flow`.

- Stage explicit paths only — never `git add .` or `git add -A`.
- Check `git diff --check` and `git diff --cached` before committing.
- Author: `ChamathDilshanC` with the owner-verified email. No `Co-authored-by` trailers and no tool or assistant attribution.

## 7. Testing requirements

- Add or update tests for every behaviour change; bug fixes get a regression test.
- Run all checks listed in [docs/QUALITY_GATES.md](docs/QUALITY_GATES.md) that exist in the repository you changed.
- Report real results only: Passed, Failed, Not applicable, Not run, or Blocked.

## 8. Documentation maintenance

Documentation is part of every change, in the same pull request:

- Review the root README and every affected submodule README.
- Update the PRD, architecture (including Mermaid diagrams), design system, AI system, or ADRs when your change affects them.
- Keep `AGENTS.md` and all `CLAUDE.md` files in sync when workflows or commands change.
- Never put real credentials in documentation.

## 9. Pull request process

```bash
git push -u origin <branch>
gh pr create --base main --head <branch> --title "<type>(<scope>): <description>" --body-file <file>
```

Every PR description has these sections: Summary, Changes, Architecture Impact, Documentation Updates, Testing and Validation, Security and Performance, Breaking Changes, Deployment and Migration Notes, and the Review Checklist from [AGENTS.md](AGENTS.md).

## 10. Review and merge requirements

- All required CI checks pass and required reviews are satisfied; no merge conflicts.
- Merge with a merge commit: `gh pr merge <number> --merge --delete-branch=false`.
- Never use admin overrides or bypass checks.
- Merge submodule PRs before the parent PR that updates their pointers.

## 11. Branch preservation policy

Branches are permanent project history. After merging, **never delete** the local or remote branch, and never force-push, reset, or rewrite history. Verify after merging:

```bash
git branch --list <branch>
git ls-remote --heads origin refs/heads/<branch>
```

## 12. Reporting issues

Open a GitHub issue in the repository where the problem lives (`quizora-frontend`, `quizora-backend`, `quizora-infra`, or `quizora-ai` for docs and cross-cutting topics). Include steps to reproduce, expected and actual behaviour, and environment details. Do not include secrets or personal data.

No dedicated security disclosure channel has been set up yet. For a suspected vulnerability, contact the maintainer privately through GitHub instead of opening a public issue.

## 13. Changelog expectations

No `CHANGELOG.md` exists yet. It will be added once there are user-visible releases, using the categories Added, Changed, Fixed, Improved, Security, Deprecated, and Removed.

## 14. Security and sensitive data

- Never commit `.env` files, Terraform state, real `*.tfvars`, API keys, or tokens.
- Use `.env.example` with safe placeholders.
- Never log secrets, tokens, or full document contents.
- Correct quiz answers must never be sent to the browser before submission.
