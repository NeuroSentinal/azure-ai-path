# Repository Audit

Scope: all tracked files (`.gitignore`, `docs/Azure-AI-Learning-Path-2026.md` (1888 lines), `docs/Phase-0-Python-Curriculum.md` (4961 lines)).

## 1. TODO/FIXME comments

None found. `grep -rnE "TODO|FIXME"` matches nothing outside this file.

## 2. Tests

No test suite exists. There are no test files, no `requirements.txt`, `pyproject.toml`, `Makefile` or CI config. Nothing was run. The repo is documentation only. The Python snippets in the curriculum are inline examples, not executable tests.

## 3. Dependencies

No manifests exist, so nothing is pinned or unpinned in the repo itself. Note: the curriculum teaches `pip`/venv use. Check that its install examples pin versions (`pkg==x.y.z`), and review them for staleness as SDKs change.

## 4. Security smells

- Secrets: none found. Matches for "secret", "token" and "key" are teaching text or variable names, such as a `secret = 7` guessing game and token-cost maths. No private keys or credential strings turned up.
- `.gitignore` already excludes `.env`, `.venv/`, `logs/` and `transcripts/`. Good.
- Broad permissions: none found (no scripts, no `chmod`).
- Container images: no Dockerfiles or manifests, so no unpinned images.

## Recommendations

- Add a `requirements.txt` with pinned versions if the code samples become runnable.
- Add a secret-scanning pre-commit hook (e.g. gitleaks) before adding real code or config.
