# Repository Audit

## Scope
Tracked files: `.gitignore`, `docs/Azure-AI-Learning-Path-2026.md`, `docs/Phase-0-Python-Curriculum.md` (plus a prior `AUDIT.md`, now overwritten). The repo is documentation only; there is no source code.

## 1. TODO/FIXME comments
None found. A case-sensitive grep for `TODO` and `FIXME` across the repo, excluding `.git`, returned no matches.

## 2. Tests
No test suite exists. There are no test files, no `pytest.ini`, `requirements.txt`, `pyproject.toml`, `package.json` or `Makefile`, and no CI config. I ran nothing, so there are no failures to report.

## 3. Dependencies
No dependency manifests or lockfiles exist, so nothing can be outdated or unpinned today.
The docs tell the reader to build a Python project later (venv, uv/pip, `.env`). When that code is added:
- Pin versions in a lockfile (`uv.lock`, or `pip-compile` with hashes).
- Pin Azure/OpenAI SDK versions, because those APIs change quickly.

## 4. Security smells
- **Secrets:** none found. Grep hits for "token", "password" and "secret" are all prose, such as LLM tokens and the GitHub 2FA instructions. No private keys or API keys are present.
- **`.gitignore`:** it covers `.env`, `.venv/`, `__pycache__/`, `logs/` and `transcripts/`, which is good. Consider also ignoring `*.pem`, `*.key`, `.env.*` (keeping `!.env.example`) and `.azure/`. `.env.local` and `.env.prod` are currently not ignored.
- **Broad permissions:** no `chmod 777`, no wildcard IAM or RBAC grants, and no scripts.
- **Container images:** none. There are no Dockerfiles, compose files or Kubernetes manifests, so there are no unpinned images.
- **Personal data:** `docs/Azure-AI-Learning-Path-2026.md` names an employer tenant ("HYLIFE") in the text. Check that you are happy for that to be in a repo that may become public.

## Summary
There are no blocking findings. The only suggestions are the `.gitignore` hardening above and pinning dependencies once code is added.
