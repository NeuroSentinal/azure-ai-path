# Repository Audit

**Scope:** all tracked files (`.gitignore`, `AUDIT.md`, `docs/Azure-AI-Learning-Path-2026.md`, `docs/Phase-0-Python-Curriculum.md`). The repo is documentation only: no source code, manifests, Dockerfiles or CI config.

## 1. TODO/FIXME comments

None found. `grep -rnE "TODO|FIXME"` returns no matches outside this file.

## 2. Tests

No test suite exists. There are no test files, no `pytest`/`tox` config, no `package.json`, no `Makefile` and no CI workflow. Nothing was run.

Note: the curriculum describes exercises and code, but none of it is committed as runnable code.

## 3. Dependencies (outdated / unpinned)

There is no lockfile or requirements file. The docs tell the reader to install packages without version pins:

| Location | Command | Issue |
|---|---|---|
| `docs/Azure-AI-Learning-Path-2026.md:487` | `pip install azure-ai-projects azure-identity` | unpinned |
| `docs/Azure-AI-Learning-Path-2026.md:1117` | `pip install azure-ai-projects azure-identity azure-search-documents azure-ai-evaluation` | unpinned |
| `docs/Azure-AI-Learning-Path-2026.md:1207` | `pip install agent-framework` | unpinned |
| `docs/Azure-AI-Learning-Path-2026.md:1565` | `pip install -U uv` (devcontainer `postCreateCommand`) | unpinned, always upgrades |
| `docs/Phase-0-Python-Curriculum.md:2713` | `pip install httpx` | unpinned |
| `docs/Phase-0-Python-Curriculum.md:2714` | `pip install "openai>=1.0"` | lower bound only |
| `docs/Phase-0-Python-Curriculum.md:2755`, `:2845` | `uv pip install httpx openai python-dotenv` | unpinned |
| `docs/Azure-AI-Learning-Path-2026.md:47`, `:49` | `brew install python@3.12 uv git azure-cli ...` | Homebrew floats to latest (python is pinned to 3.12) |

Recommendation: if code is added, commit a `requirements.txt` or `uv.lock` with exact versions or hashes. Some of these docs describe 2026 product states that I could not verify, for example the GitHub Models retirement and Microsoft Agent Framework 1.0 GA. Re-check them before relying on them.

## 4. Security smells

- **Secrets in files:** none found. I grepped for AWS-style keys, `sk-` keys, `ghp_` tokens, private-key blocks and long base64 strings. The only matches were prose that mentions passwords and tokens.
- **`.gitignore`:** it covers `.env`, `.venv/`, `logs/` and `transcripts/`. It has no `*.pem`, `*.key`, `.azure/` or `.azure*` patterns. `azd` and `az` can write local state, so consider adding them.
- **Unpinned container images** (in example manifests and commands):
  - `docs/Azure-AI-Learning-Path-2026.md:1725`: `mcr.microsoft.com/azure-cognitive-services/textanalytics/sentiment:latest`
  - `docs/Azure-AI-Learning-Path-2026.md:1764`: the same image, `:latest`, in a `docker run` command
  - `docs/Azure-AI-Learning-Path-2026.md:1803`: `ollama/ollama:latest`
  - Line 1705 says `:latest` is acceptable for labs. Pin tags or digests for anything beyond a lab.
- **Broad permissions:** no `chmod 777`, `sudo`, privileged containers or wildcard IAM found. The only wildcard is an egress allowance to `*.cognitiveservices.azure.com` (line 1705), which is required by the product.
- **Supply chain:** there are no `curl | sh` installers. All installs go through brew or pip, unpinned (see section 3).
- **Docs content:** the docs correctly recommend managed identity and RBAC over API keys, and warn never to commit `.env`.

## Summary

| Area | Result |
|---|---|
| TODO/FIXME | 0 |
| Tests | none exist |
| Unpinned deps | about 8 spots in docs |
| Secrets | none |
| `:latest` images | 3 |
