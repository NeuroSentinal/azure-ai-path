# Repository Audit

**Scope:** all tracked files (`.gitignore`, `docs/Azure-AI-Learning-Path-2026.md` (1888 lines), `docs/Phase-0-Python-Curriculum.md` (4961 lines)). The repo is documentation only; there is no source code, manifest or CI config.

## 1. TODO / FIXME comments

None found (`grep -rnE "TODO|FIXME"` over all tracked files returned no matches).

## 2. Tests

No test suite exists (no test files, no `pytest`/`package.json`/Makefile/CI config). Nothing was run.

## 3. Dependencies (outdated / unpinned)

There are no dependency manifests. The docs contain install snippets that are all unpinned, which matters if learners copy them into real projects:

| File:line | Snippet |
|---|---|
| Azure-AI-Learning-Path-2026.md:487 | `pip install azure-ai-projects azure-identity` |
| Azure-AI-Learning-Path-2026.md:1117 | `pip install azure-ai-projects azure-identity azure-search-documents azure-ai-evaluation` |
| Azure-AI-Learning-Path-2026.md:1207 | `pip install agent-framework` |
| Azure-AI-Learning-Path-2026.md:1565 | `"postCreateCommand": "pip install -U uv"` (floating version) |
| Phase-0-Python-Curriculum.md:2713-2714 | `pip install httpx`, `pip install "openai>=1.0"` python-dotenv (lower bound only) |
| Phase-0-Python-Curriculum.md:2755, 2845, 2985 | `uv pip install httpx openai python-dotenv` |

Recommendation: where a `requirements.txt` is taught (Phase-0 ~line 2739), show pinned versions (`pip freeze` or `uv pip compile`). I did not check the latest versions of these packages against a registry. The date-specific claims in the docs (e.g. "Agent Framework 1.0 GA April 3, 2026") were not verified.

## 4. Security smells

- **Secrets in files:** none found. A scan for `sk-`, `AKIA`, private-key headers and hard-coded `key = "..."` values matched nothing. `.gitignore` excludes `.env`, `.venv/`, `logs/` and `transcripts/`.
- **Unpinned container images** (in example YAML within the docs):
  - Azure-AI-Learning-Path-2026.md:1725 `mcr.microsoft.com/azure-cognitive-services/textanalytics/sentiment:latest`
  - Azure-AI-Learning-Path-2026.md:1803 `ollama/ollama:latest`

  Pin a version tag or, better, a digest.
- **Broad permissions:** no `chmod 777`, `sudo`, or wildcard IAM/role grants found.
- Minor: `.gitignore` doesn't list other common secret files (`*.pem`, `*.key`, `.env.*`). Consider adding them.

## Summary

Low risk. The main items are the two `:latest` image tags and the unpinned `pip install` examples.
