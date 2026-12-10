# Repository Audit

**Scope:** all tracked files (`.gitignore`, `AUDIT.md`, `docs/Azure-AI-Learning-Path-2026.md`, `docs/Phase-0-Python-Curriculum.md`). The repo contains documentation only, with no source code.

## 1. TODO/FIXME comments

None found. A case-sensitive grep for `TODO` and `FIXME` across the repo (excluding `.git` and this file) returned no matches.

## 2. Tests

No test suite exists. There are no test files, no `pytest`/`tox` config, no `package.json`/`Makefile`, and no CI workflows. Nothing was run, so there are no failures to report.

## 3. Dependencies

No dependency manifests exist (`requirements.txt`, `pyproject.toml`, `package.json`, lockfiles), so there is nothing to check for outdated or unpinned versions.

Note: the curriculum docs teach a Python setup (`.venv`, uv/pip). When the learner's code is added, commit pinned dependencies (a lockfile or `==` pins).

## 4. Security smells

- **Secrets:** no credentials, keys, tokens, or private-key blocks found. Grep hits for "secret", "token" and "password" are prose about concepts such as LLM tokens.
- **`.gitignore`:** it correctly excludes `.env`, `.venv/`, `logs/`, `transcripts/`, `__pycache__/` and `*.pyc`. It does not cover other secret-bearing patterns, so consider adding `.env.*`, `*.pem`, `*.key` and `*.tfstate`.
- **Broad permissions:** no `chmod`, IAM role, or permission config in the repo.
- **Container images:** no Dockerfiles, compose files, or manifests, so there are no unpinned images.
- **Docs hygiene:** the guide mentions a work tenant name (HYLIFE) in the personal-account advice. This is not a secret, but check it is acceptable in a repo that may become public.

## Summary

| Area | Result |
|---|---|
| TODO/FIXME | 0 |
| Tests | none exist |
| Dependencies | no manifests |
| Security | no findings; minor `.gitignore` hardening suggested |
