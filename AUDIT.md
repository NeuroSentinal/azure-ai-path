# Repository Audit

Scope: `/w/repo`. Tracked files: `.gitignore`, `docs/Azure-AI-Learning-Path-2026.md` (1888 lines), `docs/Phase-0-Python-Curriculum.md` (4961 lines), and this file.

The repo holds documentation only. It has no source code, manifests, lockfiles, CI config, or containers.

## 1. TODO/FIXME comments

None found. A case-sensitive grep for `TODO|FIXME` across the repo (excluding `.git`) matched nothing outside the previous `AUDIT.md`.

## 2. Tests

No test suite exists. There are no test files, no `pytest`/`tox`/`package.json`/`Makefile` config, and no CI workflows. Nothing was run.

Note: the curriculum docs teach Python and reference a future project skeleton, but that code isn't in this repo.

## 3. Dependencies

No dependency manifests are present (`requirements.txt`, `pyproject.toml`, `package.json`, lockfiles, Dockerfiles). I found nothing to flag as outdated or unpinned.

If the code described in the docs is added later, I'd suggest:
- Commit a lockfile (`uv.lock` or pinned `requirements.txt`).
- Pin SDK versions for the Azure and OpenAI libraries the curriculum uses.

## 4. Security smells

- **Secrets in files:** none found. A grep for `password`, `secret`, `api key`, `token`, `AKIA`, and private-key headers matched only prose in the docs, such as "tokens" in the LLM sense and advice on using `.env`.
- **`.gitignore`:** it ignores `.env`, `.venv/`, `__pycache__/`, `logs/`, and `transcripts/`. This is good. It doesn't cover other common secret files such as `*.pem`, `*.key`, or `.env.*`. Consider adding them.
- **Broad permissions:** no `chmod`, IAM, or RBAC configuration is present.
- **Unpinned container images:** no Dockerfiles or compose files exist.
- **Privacy:** the docs mention an employer tenant name ("HYLIFE") in `docs/Azure-AI-Learning-Path-2026.md`. This isn't a secret, but check that you're happy for it to be public if the repo is ever published.

## Summary

| Area | Result |
|---|---|
| TODO/FIXME | 0 |
| Tests | none exist |
| Dependencies | no manifests |
| Security | no findings. Minor suggestion: broaden `.gitignore` |
