# Repository Audit

Scope: all tracked files (`.gitignore`, `docs/Azure-AI-Learning-Path-2026.md`, `docs/Phase-0-Python-Curriculum.md`). The repo is documentation only.

## 1. TODO/FIXME comments

None. A case-sensitive grep for `TODO` and `FIXME` found no matches outside the previous `AUDIT.md`.

## 2. Tests

No test suite exists. The repo has no test files, test config, `Makefile`, CI workflows, or package manifests. I ran nothing, so there are no failures to report.

## 3. Dependencies

There are no dependency manifests, such as `requirements.txt`, `pyproject.toml`, `package.json`, or lockfiles. So nothing is outdated or unpinned today.

Note: the curriculum tells the learner to create Python projects with uv/pip and a `.env` file. When those projects are added, pin versions and commit a lockfile.

## 4. Security smells

- **Secrets:** none found. The grep hits for "token", "password" and "secret" are prose (LLM tokens, UI labels, and advice to keep `.env` out of git).
- **`.gitignore`:** it covers `.env`, `.venv/`, `__pycache__/`, `logs/` and `transcripts/`. It doesn't cover other common secret or key files such as `*.pem`, `*.key`, `.env.*`, or `*.tfstate`. Consider adding them.
- **Broad permissions:** none found. No `chmod 777` and no scripts.
- **Container images:** none. No Dockerfiles or compose files, so no unpinned images.
- **Privacy (minor):** `docs/Azure-AI-Learning-Path-2026.md` names an employer tenant ("HYLIFE"). Check that you're comfortable with that in a repo that may become public.

## Summary

There are no actionable findings. The only suggestion is to extend `.gitignore` for secret file patterns before any code is added.
