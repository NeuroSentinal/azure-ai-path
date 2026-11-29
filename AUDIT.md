# Repository Audit

Scope: all tracked files (`.gitignore`, `docs/Azure-AI-Learning-Path-2026.md`, `docs/Phase-0-Python-Curriculum.md`). The repo contains documentation only; no source code.

## 1. TODO/FIXME Comments

None found (`grep -rnE "TODO|FIXME"` over the repo, excluding `.git` and this file).

## 2. Tests

No test suite exists: no test files, no test runner config, no CI config. Nothing was run.

## 3. Dependencies

No manifests (`requirements.txt`, `pyproject.toml`, `package.json`, lockfiles) exist, so nothing is pinned or outdated in the repo itself.
Note: the curriculum has learners install Python packages and Azure SDKs. If example code is later added, pin versions and commit a lockfile.

## 4. Security Smells

- Secrets: no API keys, tokens, private keys or credentials found. Keyword matches in the docs are prose (e.g. "token cost", a `secret = 7` guessing-game exercise).
- Broad permissions: no `chmod 777`, no scripts, and no IAM or role definitions.
- Container images: no Dockerfiles or compose or Kubernetes manifests, so no unpinned images.
- `.gitignore` already excludes `.env`, `.venv/`, `logs/` and `transcripts/`. That is good, since these are the likely places for secrets to end up once code is added.

## Summary

Nothing actionable. Low risk, since the repo is docs only.
