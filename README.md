# vscode_utils

<!-- TODO: Replace this line with a 2-3 sentence description of what this project does. -->

---

## Table of Contents

- [Setup](#setup)
- [Project Structure](#project-structure)
- [Development Tasks](#development-tasks)
- [Agentic Workflows](#agentic-workflows)
  - [Slash Commands](#slash-commands)
  - [Agents](#agents)
  - [Auto-approved Permissions](#auto-approved-permissions)
- [Toolchain](#toolchain)
- [Conventions](#conventions)

---

## Setup

Requires [uv](https://docs.astral.sh/uv/getting-started/installation/).

```bash
uv sync
```

This creates and populates the virtual environment automatically. No manual `venv` activation is needed — all commands are run via `uv run` or `make`.

---

## Project Structure

```
vscode_utils/
│
├── CLAUDE.md                        # Agent briefing: conventions, rules, task instructions
├── README.md                        # This file
├── Makefile                         # Standard task runner
├── pyproject.toml                   # Dependencies and tool configuration
├── .gitignore
├── .python-version                  # Pins Python version for uv
│
├── .claude/                         # Claude Code configuration
│   ├── settings.json                # Permissions and post-edit hooks
│   ├── agents/                      # Specialized sub-agents
│   │   ├── orchestrator.md          # End-to-end: feature request → pull request
│   │   ├── feature-builder.md       # Implements new features in src/
│   │   ├── tester.md                # Writes new tests (Mode A) and fixes failing tests (Mode B)
│   │   ├── linter.md                # Runs ruff + ty, fixes all issues
│   │   ├── debugger.md              # Diagnoses and fixes bugs
│   │   ├── documenter.md            # Writes and audits docstrings
│   │   ├── reviewer.md              # Code review before committing
│   │   └── pr-creator.md            # Commits, pushes, and opens pull requests
│   └── commands/                    # Custom slash commands
│       ├── ship.md                  # /ship — full feature-to-PR workflow
│       ├── test.md                  # /test — run and fix tests
│       ├── lint.md                  # /lint — lint and type-check
│       ├── debug.md                 # /debug — fix a bug
│       ├── document.md              # /document — audit and write docs
│       ├── review.md                # /review — review current diff
│       ├── pr.md                    # /pr — commit, push, open PR
│       └── new-module.md            # /new-module — scaffold a module + test file
│
├── src/
│   └── vscode_utils/
│       └── __init__.py
│
└── tests/
    └── conftest.py
```

---

## Development Tasks

All common tasks are available via `make`:

| Command | What it does |
|---|---|
| `make install` | Install all dependencies via `uv sync` |
| `make test` | Run the full test suite with pytest |
| `make lint` | Run ruff (style/imports) and ty (type checking) |
| `make fmt` | Auto-format and auto-fix with ruff; apply ty fixes |
| `make check` | Run `lint` then `test` — full pre-commit verification |
| `make clean` | Remove all cache directories and compiled files |

---

## Agentic Workflows

This project is configured for semi-autonomous development with [Claude Code](https://claude.ai/code). The `.claude/` directory contains agents and slash commands that handle entire workflows with minimal input.

### Slash Commands

Type these directly in the Claude Code chat:

#### `/ship <feature description>`
**The primary workflow command.** Hands off to the `orchestrator` agent, which drives the full lifecycle:
1. Presents a plan and waits for your approval
2. Creates a feature branch
3. Implements the feature (`feature-builder`)
4. Writes and fixes tests (`tester`)
5. Lints and type-checks (`linter`)
6. Adds docstrings (`documenter`)
7. Runs `make check` end-to-end
8. Commits, pushes, and opens a pull request (`pr-creator`)

You are only asked to confirm the plan in step 1. Everything else runs autonomously.

#### `/test`
Delegates to the `tester` agent. Runs `make test`, diagnoses failures, and fixes source code (never test files) until the suite passes clean.

#### `/lint`
Runs `make lint` inline and reports the results. If the output is clean, stops there. If there are errors — particularly `ty` type errors that require reading and fixing code — escalates to the `linter` agent to resolve them manually.

#### `/debug`
Delegates to the `debugger` agent. Accepts an error message, traceback, or just a description of unexpected behavior. Reproduces the issue, finds the root cause, makes the minimal fix, and verifies with tests.

#### `/document`
Delegates to the `documenter` agent. Audits `src/` for missing or stale docstrings and type annotations, writes Google-style docstrings for all public symbols, and runs lint to verify.

#### `/review`
Delegates to the `reviewer` agent. Runs `git diff HEAD` and evaluates all changes for correctness, type safety, error handling, and security. Reports issues by severity (CRITICAL / WARNING / SUGGESTION).

#### `/pr`
Delegates to the `pr-creator` agent. Verifies `make check` passes, stages files explicitly, commits using [Conventional Commits](https://www.conventionalcommits.org/) format, pushes the branch, and opens a PR via the `gh` CLI.

#### `/new-module <name>`
Scaffolds a new module. Prompts for a module name and one-sentence description, then creates:
- `src/vscode_utils/<name>.py` — with module docstring and placeholder
- `tests/test_<name>.py` — with a basic import and placeholder test

Runs `make lint` after creation to confirm clean.

---

### Agents

Agents are sub-processes that Claude Code can spawn to handle specialized tasks. They can be invoked by slash commands or called by other agents (e.g., the orchestrator calling the tester).

#### `orchestrator`
Top-level coordinator. Takes a feature request and manages the full pipeline from branch creation to pull request by delegating to all other agents in sequence. The only agent that should call other agents as subagents.

**When to use:** Any time you want to go from a description to a shipped PR without driving each step yourself.

#### `feature-builder`
Implements new features in `src/`. Reads existing code before writing, follows established conventions, adds type annotations and docstrings, and runs lint before finishing. Does not write tests.

**When to use:** Invoked by `orchestrator`, or directly when you have an implementation task and want tests handled separately.

#### `tester`
Two modes depending on context:
- **Mode A (write tests):** Given a new feature or module, reads the source and writes `tests/test_<module>.py` covering happy path, edge cases, and expected exceptions.
- **Mode B (fix failures):** Runs `make test`, diagnoses failures, and fixes source code until the suite passes. Treats test files as ground truth and never modifies them.

**When to use:** After implementing a feature (to write coverage), or when tests are broken (to fix them).

#### `linter`
Runs `make fmt` and `make lint`, auto-fixes everything possible, and manually resolves remaining ruff or ty errors. Never suppresses errors with `# noqa` or `# type: ignore`.

**When to use:** Before committing, after a large edit session, or when lint errors are blocking progress.

#### `debugger`
Accepts a bug description or traceback, reproduces the issue, identifies the root cause (not just the symptom), makes the minimal fix, and verifies with `make test`.

**When to use:** Something is broken and you want it diagnosed and fixed without manually tracing through the code.

#### `documenter`
Audits `src/` for undocumented public symbols, writes Google-style docstrings, and ensures all public functions have type annotations. Does not change any logic.

**When to use:** After implementing features, before opening a PR, or when docs are known to be stale.

#### `reviewer`
Reviews a diff or set of files for correctness, type safety, error handling, security issues, and style. Reports findings by severity. Does not make changes unless explicitly asked.

**When to use:** Before committing or as a pre-PR sanity check.

#### `pr-creator`
Handles the full git + GitHub workflow: verifies `make check` passes, stages files explicitly, commits with a Conventional Commits message, pushes, and opens a PR via `gh pr create`.

**When to use:** Final step of any workflow, or invoked directly via `/pr` when work on a branch is complete.

---

### Auto-approved Permissions

The following commands run without prompting for confirmation (configured in `.claude/settings.json`):

| Category | Auto-approved commands |
|---|---|
| Build & tools | `make *`, `uv *` |
| Git (read) | `git status`, `git diff *`, `git log *`, `git show *`, `git branch *` |
| Git (write) | `git add *`, `git commit *`, `git checkout *`, `git push *`, `git stash *` |
| GitHub CLI | `gh pr create *`, `gh pr view *`, `gh pr list *`, `gh issue view *`, `gh issue list *`, `gh repo view *` |

The following are **explicitly denied** and will always be blocked:

- `rm -rf *`
- `git push --force *`
- `git reset --hard *`
- `git clean -f *`
- `git checkout -- . *`

A post-edit hook also runs `ruff check --fix` automatically on every file saved by an agent.

---

## Toolchain

| Tool | Role | Config |
|---|---|---|
| [uv](https://docs.astral.sh/uv/) | Package and environment management | `pyproject.toml` |
| [ruff](https://docs.astral.sh/ruff/) | Linting and formatting | `[tool.ruff]` in `pyproject.toml` |
| [ty](https://github.com/astral-sh/ty) | Type checking | `[tool.ty]` in `pyproject.toml` |
| [pytest](https://pytest.org/) | Testing | `[tool.pytest.ini_options]` in `pyproject.toml` |
| [gh](https://cli.github.com/) | Pull request creation | System install |

Ruff is configured to enforce: pycodestyle (`E`), Pyflakes (`F`), import sorting (`I`), pyupgrade (`UP`), bugbear (`B`), and simplify (`SIM`) rules at a 100-character line length.

---

## Conventions

- Source code lives under `src/vscode_utils/`
- Tests live under `tests/` and mirror source structure: `tests/test_<module>.py`
- All public functions must have type annotations
- All public functions must have at least a one-line docstring
- Docstrings use [Google style](https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings)
- Use the `logging` module — never `print()` for diagnostic output
- Do not catch bare `Exception` — be specific about what you're catching
- Dependencies are managed exclusively in `pyproject.toml` via `uv add`
- Branch names follow `feature/<slug>`, `fix/<slug>`, `chore/<slug>`
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/): `feat(scope): description`
