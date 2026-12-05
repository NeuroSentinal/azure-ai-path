# Repository Audit

Scope: all tracked files (`.gitignore`, `docs/Azure-AI-Learning-Path-2026.md`, `docs/Phase-0-Python-Curriculum.md`). The repo is documentation only: no code, manifests, lockfiles, CI or containers.

## 1. TODO / FIXME

None found. `grep -rnE "TODO|FIXME"` over the repo, excluding `.git` and this file, returned no matches.

## 2. Tests

No test suite exists: no test files, no `pytest`/`package.json`/`Makefile` config. Nothing was run, so there are no failures to report.

## 3. Dependencies (outdated / unpinned)

No dependency manifests are committed (no `requirements.txt`, `pyproject.toml` or lockfile). The docs tell readers to install packages unpinned:

- `docs/Azure-AI-Learning-Path-2026.md:487`: `pip install azure-ai-projects azure-identity`
- `docs/Azure-AI-Learning-Path-2026.md:1117`: also `azure-search-documents azure-ai-evaluation`
- `docs/Azure-AI-Learning-Path-2026.md:1207`: `pip install agent-framework`
- `docs/Azure-AI-Learning-Path-2026.md:1565`: `pip install -U uv` in a devcontainer `postCreateCommand`
- `docs/Phase-0-Python-Curriculum.md:2713-2714`: `pip install httpx`, and `"openai>=1.0"` (a lower bound only), `python-dotenv`
- `docs/Phase-0-Python-Curriculum.md:2755-2756, 2845, 2985`: `uv pip install httpx openai python-dotenv`

Recommendation: if these become runnable projects, add a pinned `requirements.txt` or `uv.lock`. Several packages are fast-moving or preview SDKs. I did not check whether the referenced versions are current, because there is no network or registry check in this audit.

## 4. Security smells

- No real secrets found. A grep for `password`, `secret`, `api_key`, `token`, private-key headers and `AKIA`/`sk-` patterns found only placeholders and teaching examples:
  - `api_key="ollama"` (`Azure-AI-Learning-Path-2026.md:1856`)
  - `api_key="not-needed"` (`Phase-0-Python-Curriculum.md:4959`)
  - `secret = 7` (a number-guessing exercise)
- `.gitignore` excludes `.env`, `.venv/`, `logs/` and `transcripts/`. This is good practice. It does not cover other secret files such as `*.pem`, `*.key` or `.env.*`.
- No Dockerfiles or compose files, so there are no unpinned base images. The devcontainer snippet near `Azure-AI-Learning-Path-2026.md:1565` runs `pip install -U uv`, which is unpinned. Check its `image:` field if you make it a real file.
- No `chmod` or broad-permission commands found.
- The docs use an in-cluster URL (`http://ollama.ai-lab.svc.cluster.local:11434/v1`) over plain HTTP. This is acceptable inside a cluster but worth noting.

## Summary

| Area | Result |
|---|---|
| TODO/FIXME | 0 |
| Tests | none exist |
| Unpinned deps | only in doc install commands |
| Secrets | none found |
| Container images | none |
