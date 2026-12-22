# Repository Audit

Scope: all tracked files (`.gitignore`, `docs/Azure-AI-Learning-Path-2026.md`, `docs/Phase-0-Python-Curriculum.md`). The repo holds documentation only, with no source code, manifests or CI.

## 1. TODO/FIXME comments

None found. A case-sensitive grep for `TODO` and `FIXME` across the repo, excluding `.git` and this file, returned no matches.

## 2. Tests

No test suite exists. There are no test files, test config, `requirements.txt`, `pyproject.toml`, `package.json` or Makefile. Nothing was run.

## 3. Dependencies (outdated or unpinned)

The repo has no manifests. The docs tell readers to install packages without version pins:

- `docs/Azure-AI-Learning-Path-2026.md:487`: `pip install azure-ai-projects azure-identity`
- `docs/Azure-AI-Learning-Path-2026.md:1117`: `pip install azure-ai-projects azure-identity azure-search-documents azure-ai-evaluation`
- `docs/Azure-AI-Learning-Path-2026.md:1207`: `pip install agent-framework`
- `docs/Azure-AI-Learning-Path-2026.md:1565`: devcontainer `postCreateCommand` runs `pip install -U uv`, which is unpinned and always upgrades.
- `docs/Phase-0-Python-Curriculum.md:2713-2714`, `2755`, `2845`, `2985`: `httpx`, `openai` and `python-dotenv` are unpinned, or only lower-bounded (`openai>=1.0`).
- `docs/Phase-0-Python-Curriculum.md:2739`, `2756` and `3004`: these reference a `requirements.txt` that is not in the repo.

The Azure SDKs and agent frameworks change quickly, so these examples may break over time. Consider pinning versions or adding a lockfile if the examples become runnable.

I did not check whether the version-specific claims in the docs (for example the "GA on April 3, 2026" statement) are current.

## 4. Security smells

- No real secrets found. I grepped for `sk-` style keys, long hex strings, `key=` URLs and private key blocks.
- The long hex strings in `docs/Azure-AI-Learning-Path-2026.md:171` and `:1459` are public AI Skills Navigator credential URLs, not secrets.
- The mentions of keys and secrets in `docs/Phase-0-Python-Curriculum.md` are teaching text. The `secret = 7` at line 851 is a number-guessing exercise.
- `.gitignore` excludes `.env`, `.venv/`, `logs/` and `transcripts/`, which is good practice.
- No broad permissions (`chmod 777`, wildcard IAM roles) found.
- No Dockerfiles are in the repo. The devcontainer snippet at `docs/Azure-AI-Learning-Path-2026.md:1559-1568` uses a floating image tag (`mcr.microsoft.com/devcontainers/python:3.12`) and unpinned features (`azure-cli:1`, `azd:0`). None of these are pinned by digest. This is low risk, but not reproducible.

## Summary

| Area | Result |
|---|---|
| TODO/FIXME | 0 |
| Tests | None exist |
| Unpinned dependencies | About 8 install instructions in the docs |
| Security | No findings; low risk |
