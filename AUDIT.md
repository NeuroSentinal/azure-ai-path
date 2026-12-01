# Repository Audit

Scope: `/w/repo` — tracked files are `.gitignore` and two Markdown docs
(`docs/Azure-AI-Learning-Path-2026.md`, `docs/Phase-0-Python-Curriculum.md`).
It is a documentation-only repo with no source code.

## 1. TODO/FIXME comments

None found. `grep -rnE "TODO|FIXME"` returns no matches outside this file.

## 2. Tests

No test suite exists: no test files, no test config, no CI config.
Nothing was run.

## 3. Dependencies

No manifests (`requirements.txt`, `pyproject.toml`, `package.json`, lockfiles)
or Dockerfiles exist, so there is nothing to flag as outdated or unpinned.
Note: the curriculum tells readers to create their own projects with
`uv`/`pip`. Those projects should pin versions and commit a lockfile.

## 4. Security smells

- No secrets found. A grep for passwords, API keys, tokens and private-key
  headers matched only prose about concepts (LLM tokens, password-reset
  examples).
- No broad permissions (`chmod 777`), container images, or CI workflows found.
- `.gitignore` covers `.env`, `.venv/`, `__pycache__/`, `logs/` and
  `transcripts/`. Good.
- Minor: `.gitignore` lacks `.env.*`, `*.pem` and `*.key`. Variants such as
  `.env.local` would not be ignored.

## Summary

Nothing actionable. Low risk. Suggested follow-up: broaden `.gitignore`
for env variants and key files.
