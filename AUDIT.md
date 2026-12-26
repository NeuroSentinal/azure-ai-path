# Repository Audit

Scope: all tracked files (`.gitignore`, `docs/Azure-AI-Learning-Path-2026.md` (1888 lines), `docs/Phase-0-Python-Curriculum.md` (4961 lines)). The repo is documentation only.

## 1. TODO/FIXME comments

None found. `grep -rnE "TODO|FIXME"` outside `.git` matched nothing (apart from the previous AUDIT.md).

## 2. Tests

No test suite exists. There are no test files, no `requirements.txt` or `pyproject.toml`, no `Makefile` and no CI config. I ran nothing. The Python snippets in the curriculum are inline examples, not executable tests.

## 3. Dependencies

No dependency manifests, lockfiles or container files exist, so nothing is outdated or unpinned in the repo itself.
- If code from the curriculum is added later, pin its dependencies, for example with a `requirements.txt` or lockfile.
- The docs are dated 2026 and name specific Azure certifications and model names. Check them periodically, because they go stale.

## 4. Security smells

- No secrets found. Matches for "secret", "token" and "key" in the docs are prose or sample variables (`secret = 7`, token-cost math).
- No private key blocks, no broad permissions (`chmod 777`) and no container images.
- `.gitignore` already excludes `.env`, `.venv/`, `logs/` and `transcripts/`, which is good.
- The curriculum teaches API key and Entra token handling (Phase 0, Day 8). Check that the examples read keys from environment variables and don't hardcode them.

## Summary

Nothing is actionable. The main gap is that the repo has no tests, no dependency manifest and no CI. That is only a concern if code is added.
