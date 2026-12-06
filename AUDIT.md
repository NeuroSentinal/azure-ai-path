# Repository Audit

**Scope:** all tracked files. The repo is docs-only: `.gitignore`, `docs/Azure-AI-Learning-Path-2026.md` (1888 lines) and `docs/Phase-0-Python-Curriculum.md` (4961 lines). It has no source code, manifests or CI.

## 1. TODO / FIXME comments

None. `grep -rnE "TODO|FIXME"` over the repo (excluding `.git`) returns no matches.

Both docs use `- [ ]` checklist items. These are learner checklists, not work markers.

## 2. Tests

No test suite exists. There are no test files, no `pytest`/`package.json`/`Makefile` config and no CI workflows, so I ran nothing.

The curriculum teaches Python and may later generate code, but none is committed here.

## 3. Dependencies (outdated or unpinned)

There are no manifests or lockfiles. The docs tell the reader to install packages without pinning versions:

| Location | Command | Issue |
|---|---|---|
| `docs/Azure-AI-Learning-Path-2026.md:487` | `pip install azure-ai-projects azure-identity` | unpinned |
| `docs/Azure-AI-Learning-Path-2026.md:1117` | `pip install azure-ai-projects azure-identity azure-search-documents azure-ai-evaluation` | unpinned; the Azure SDKs change quickly |
| `docs/Azure-AI-Learning-Path-2026.md:1207` | `pip install agent-framework` | unpinned |
| `docs/Azure-AI-Learning-Path-2026.md:1565` | `"postCreateCommand": "pip install -U uv"` | floating upgrade in a devcontainer, so builds aren't reproducible |
| `docs/Phase-0-Python-Curriculum.md:2713-2714` | `pip install httpx`, `"openai>=1.0"` | unpinned or lower-bound only |
| `docs/Phase-0-Python-Curriculum.md:2755,2845,2985` | `uv pip install httpx openai python-dotenv` | unpinned |

`Phase-0-Python-Curriculum.md:2852` runs `uv pip freeze > requirements.txt`. That is good practice, but the docs don't say to commit or hash-pin the result.

I couldn't check "outdated" against a registry, because there are no versions to compare.

## 4. Security smells

**Secrets:** none found. I searched for key and token patterns, `sk-` prefixes and private-key headers. The only credential-like text is the placeholder `ApiKey=<key>` (`Azure-AI-Learning-Path-2026.md:1767`). `.gitignore` excludes `.env`, `.venv/`, `logs/` and `transcripts/`.

**Unpinned container images** (mutable `:latest` tags):
- `docs/Azure-AI-Learning-Path-2026.md:1725`: `mcr.microsoft.com/azure-cognitive-services/textanalytics/sentiment:latest` (Kubernetes manifest)
- `docs/Azure-AI-Learning-Path-2026.md:1764`: same image in a `docker run` example
- `docs/Azure-AI-Learning-Path-2026.md:1803`: `ollama/ollama:latest`

Pin these to a version tag or, better, a digest.

**Broad permissions:** none in code. The docs recommend least-privilege RBAC (`Cognitive Services User`, `Search Index Data Reader`) and managed identity over keys.

**Other notes:**
- The Cognitive Services container examples pass `ApiKey=` on the command line or in env vars. Prefer a Kubernetes Secret over a literal in the manifest.
- `Azure-AI-Learning-Path-2026.md:61` mentions an employer tenant name (`HYLIFE`). This is minor information disclosure if the repo is made public.

## Summary

| Area | Result |
|---|---|
| TODO/FIXME | 0 |
| Tests | none exist |
| Unpinned deps | about 8 doc instances |
| Secrets | none |
| Unpinned images | 3 (`:latest`) |
