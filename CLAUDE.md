# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Coursework for LLM Zoomcamp, a course on LLM and agentic development. The repo currently holds only the environment setup: there is no source code, test suite, or linter configured yet.

## Commands

Dependencies are managed with uv (`pyproject.toml` and `uv.lock`); use `uv add` rather than `pip install`.

```bash
uv sync                  # install locked dependencies into .venv
uv add <package>         # add a dependency
uv run jupyter notebook  # start Jupyter
uv run python <file>     # run a script in the project environment
```

## Environment

- Requires Python 3.14 or later.
- The project is not an installable package (`pyproject.toml` has no build system).
- Secrets go in a git-ignored `.env` at the repo root, loaded with `load_dotenv()` from `python-dotenv`.
- The main libraries are `openai` (LLM calls) and `minsearch` (in-memory search for retrieval).

## Commits

Commit automatically, without asking, as soon as a logically complete chunk of work is done and checked.

- One commit per isolated feature, fix, or chore. Never mix unrelated changes; split them into separate commits.
- Use Conventional Commits: `type: short description`, where type is `feat`, `fix`, `docs`, `refactor`, `test`, or `chore`.
- Stage files by name rather than with `git add -A`, and leave out changes that aren't part of the chunk.
- Commit to the current branch. Don't push unless asked.
