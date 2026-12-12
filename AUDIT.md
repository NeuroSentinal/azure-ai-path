# Repository Audit

**Scope:** all tracked files (`.gitignore`, `docs/Azure-AI-Learning-Path-2026.md`, `docs/Phase-0-Python-Curriculum.md`). The repo is documentation only (Markdown, about 6,850 lines). It has no source code, manifests or CI config.

## 1. TODO/FIXME comments

None found. A search for `TODO` and `FIXME` across the repo, excluding `.git` and this file, returned no matches.

## 2. Tests

No test suite exists. There are no test files, no `pytest`/`package.json`/`Makefile` config and no CI workflows, so nothing was run.

## 3. Dependencies

There are no manifest or lock files (`requirements.txt`, `pyproject.toml`, `package.json`), so nothing can be checked for outdated versions. The docs tell readers to install packages without pinning versions:

- `docs/Azure-AI-Learning-Path-2026.md:487`: `pip install azure-ai-projects azure-identity`
- `docs/Azure-AI-Learning-Path-2026.md:1117`: adds `azure-search-documents azure-ai-evaluation`
- `docs/Azure-AI-Learning-Path-2026.md:1207`: `pip install agent-framework`
- `docs/Azure-AI-Learning-Path-2026.md:1565`: `pip install -U uv` in a devcontainer `postCreateCommand`
- `docs/Phase-0-Python-Curriculum.md:2713-2714`: `pip install httpx` and `pip install "openai>=1.0"` (the lower bound is open-ended)
- `docs/Phase-0-Python-Curriculum.md:2755`: `uv pip install httpx openai python-dotenv`

These are teaching snippets, so the risk is low. If the snippets are meant to be reproducible, add pinned versions or a `requirements.txt`.

## 4. Security smells

- **Secrets:** no API keys, tokens, private keys or credentials were found in tracked files. Matches for "token" and "secret" are prose or cost-math examples. `.env` is in `.gitignore`, which is good.
- **Unpinned container images** (all in the Azure doc):
  - `:1725`: `mcr.microsoft.com/azure-cognitive-services/textanalytics/sentiment:latest` in a Kubernetes manifest
  - `:1764`: the same image with `:latest` in a `docker run` command
  - `:1803`: `ollama/ollama:latest` in a manifest

  Line 1705 says to pin exact tags and that `:latest` is "acceptable for labs". Consider pinning tags or digests in the examples so readers don't copy `:latest` into production.
- **Broad permissions:** no `chmod 777`, privileged containers or wildcard IAM roles were found. The only wildcard is the egress hostname `*.cognitiveservices.azure.com` at line 1705, which is needed for container billing.
- **`.gitignore`:** it covers `.env`, `.venv/`, `logs/` and `transcripts/`. It doesn't list `*.pem`, `*.key` or `.env.*`. Adding them is cheap insurance.

## Summary

| Area | Result |
|---|---|
| TODO/FIXME | 0 |
| Tests | none exist |
| Dependencies | unpinned `pip install` examples, no manifests |
| Secrets | none found |
| Container images | 3 `:latest` references in examples |
