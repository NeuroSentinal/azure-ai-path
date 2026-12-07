# Repository Audit

Scope: tracked files are `.gitignore`, `AUDIT.md`, `docs/Azure-AI-Learning-Path-2026.md` and `docs/Phase-0-Python-Curriculum.md`. This is a documentation-only repo with no source code, manifests, or CI.

## 1. TODO/FIXME comments

None found. A case-sensitive grep for `TODO` and `FIXME` across the repo (excluding `.git`) matched nothing outside the previous AUDIT.md.

## 2. Tests

No test suite exists: no test files, no `pytest`/`package.json`/`Makefile` config. Nothing was run.

## 3. Dependencies (outdated / unpinned)

There are no manifests (`requirements.txt`, `pyproject.toml`, `package.json`). The docs do tell readers to install packages without pinning them:

- `docs/Azure-AI-Learning-Path-2026.md:487`: `pip install azure-ai-projects azure-identity`
- `docs/Azure-AI-Learning-Path-2026.md:1117`: `pip install azure-ai-projects azure-identity azure-search-documents azure-ai-evaluation`
- `docs/Azure-AI-Learning-Path-2026.md:1207`: `pip install agent-framework`
- `docs/Azure-AI-Learning-Path-2026.md:1565`: devcontainer `postCreateCommand` runs `pip install -U uv`, which is unpinned and upgrades to the latest.
- `docs/Phase-0-Python-Curriculum.md:2713-2714, 2755, 2845, 2985`: `httpx`, `python-dotenv` and `openai` are unpinned. Only `"openai>=1.0"` has a lower bound.

Recommendation: if the lessons are meant to be reproducible, pin versions or add a `requirements.txt` and lockfile. Version-currency claims in the docs, such as MAF 1.0 GA and the model names, could not be checked offline.

## 4. Security smells

- No secrets found. Searches for API keys, private keys, long tokens and passwords matched only teaching text, such as the token-cost examples and `secret = 7` in the number-guessing exercise.
- `.gitignore` excludes `.env`, `.venv/`, `logs/` and `transcripts/`, which is good. It does not exclude `*.pem`, `*.key`, or `.env.*` variants (for example `.env.local`).
- The long hex strings in `docs/Azure-AI-Learning-Path-2026.md` (lines 171 and 1459) are public Microsoft credential URLs, not secrets.
- No Dockerfiles, compose files, or Kubernetes manifests exist, so there are no unpinned container images or broad permissions in the repo.
- The devcontainer snippet at `docs/Azure-AI-Learning-Path-2026.md:~1565` is documentation only. Check that its base image is pinned if readers copy it.

## Summary

The repo is low risk. The only suggestions are to pin the documented package versions and to broaden `.gitignore` with `.env.*`, `*.pem` and `*.key`.
