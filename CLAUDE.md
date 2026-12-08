# Claude Code Project Instructions — Quizora AI

@AGENTS.md

## Operating rules

- Read and follow the canonical AGENTS.md policy before making changes.
- Read applicable nested instructions (`frontend/AGENTS.md`, `backend/AGENTS.md`, `infra/AGENTS.md` and their `CLAUDE.md`) and the project documentation listed in AGENTS.md.
- Follow the source header, author/date, function and component documentation standards for all applicable changed files.
- Follow the mandatory branching, validation, documentation, commit, pull request, safe merge and branch preservation policies — independently in every affected repository (parent and submodules).
- Merge submodule pull requests first, then update the submodule pointer in this parent repository through its own branch and pull request.
- Never add `Co-authored-by` trailers or assistant/model attribution to commits, pull requests, or documentation.
- If imported instructions are unavailable, open AGENTS.md directly.
- If instructions conflict, investigate and report the conflict before proceeding with an affected operation.

## Project commands

```bash
# Clone with submodules
git clone --recurse-submodules https://github.com/ChamathDilshanC/quizora-ai.git

# Initialize or refresh submodules in an existing clone
git submodule update --init --recursive

# Inspect submodule pointers
git submodule status
```

Application build, test, and run commands do not exist yet; each submodule README will list them once its project is scaffolded.
