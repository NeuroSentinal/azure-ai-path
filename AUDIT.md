# Repository Audit

**Scope:** all tracked files. The repo is documentation only:
`.gitignore`, `docs/Azure-AI-Learning-Path-2026.md` (1888 lines) and `docs/Phase-0-Python-Curriculum.md` (4961 lines).
There is no source code, no manifests and no CI config.

## 1. TODO / FIXME comments

None. `grep -rnE "TODO|FIXME"` over the repo, excluding `.git` and this file, returned no matches.

## 2. Tests

No test suite exists. There are no test files, test config, `Makefile`, `package.json` or `pyproject.toml`, so I ran nothing. No failures to report.

## 3. Dependencies (outdated or unpinned)

There are no manifests. The docs tell the reader to install packages without pinning versions:

| Location | Command | Issue |
|---|---|---|
| `docs/Azure-AI-Learning-Path-2026.md:487` | `pip install azure-ai-projects azure-identity` | unpinned |
| `docs/Azure-AI-Learning-Path-2026.md:1117` | `pip install azure-ai-projects azure-identity azure-search-documents azure-ai-evaluation` | unpinned |
| `docs/Azure-AI-Learning-Path-2026.md:1207` | `pip install agent-framework` | unpinned |
| `docs/Azure-AI-Learning-Path-2026.md:1565` | `pip install -U uv` (devcontainer `postCreateCommand`) | unpinned, always upgrades |
| `docs/Phase-0-Python-Curriculum.md:2713` | `pip install httpx` | unpinned |
| `docs/Phase-0-Python-Curriculum.md:2714` | `pip install "openai>=1.0"` | lower bound only |
| `docs/Phase-0-Python-Curriculum.md:2755` | `uv pip install httpx openai python-dotenv` | unpinned |

Mitigations: the curriculum does use `uv pip freeze > requirements.txt` (line 2852), which would pin versions. Nothing is committed.
Several of the Azure SDK packages are fast-moving, so unpinned installs will drift.

I did not check whether the packages are outdated, because no versions are declared.

## 4. Security smells

- **No secrets found.** There are no keys, tokens or private key blocks. The long hex strings are Microsoft credential URLs (`Azure-AI-Learning-Path-2026.md:171`, `:1459`).
- **`.gitignore` covers `.env`, `.venv/`, `logs/` and `transcripts/`.** This is good.
- **Unpinned container images (`:latest`) in example manifests:**
  - `docs/Azure-AI-Learning-Path-2026.md:1725`: `mcr.microsoft.com/azure-cognitive-services/textanalytics/sentiment:latest`
  - `docs/Azure-AI-Learning-Path-2026.md:1763-1764`: the same image in a `docker run` example
  - `docs/Azure-AI-Learning-Path-2026.md:1803`: `ollama/ollama:latest`. The pod also uses `runtimeClassName: nvidia`, which gives it GPU access.
  Pin a version tag or a digest.
- **Credentials passed as arguments (`Azure-AI-Learning-Path-2026.md:1765-1767`).** The `docker run ... ApiKey=<key>` example puts the key in shell history and the process list. It is only a placeholder, but the docs should recommend an env file or a Kubernetes Secret.
- **Example manifests set no `securityContext`** (non-root, read-only root filesystem, dropped capabilities). Not checked in detail.
- **No broad permissions found.** There are no `chmod 777` commands or wildcard RBAC rules. I found no `curl | sh` pipes.

## Summary

| Area | Result |
|---|---|
| TODO/FIXME | none |
| Tests | none exist |
| Dependencies | unpinned install commands in docs |
| Security | no secrets; `:latest` images and a key passed as a CLI argument in examples |
