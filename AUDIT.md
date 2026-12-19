# Repository Audit

**Scope:** all tracked files. The repo holds only Markdown docs and a `.gitignore`. It has no source code, manifests, or CI.

| File | Lines |
|---|---|
| `docs/Azure-AI-Learning-Path-2026.md` | 1888 |
| `docs/Phase-0-Python-Curriculum.md` | 4961 |

## 1. TODO/FIXME comments

None. A search for `TODO` and `FIXME` (excluding `.git`) matched nothing outside the previous `AUDIT.md`.

## 2. Tests

There is no test suite. The repo has no test files, test config, `requirements.txt`, `pyproject.toml`, `package.json` or `Makefile`. I ran no tests, so there are no failures to report.

The curriculum contains Python snippets, but they are embedded in prose and nothing runs them. Their correctness is unchecked. If that matters, extract the snippets and run them in CI, or add a Markdown link checker.

## 3. Dependencies (outdated or unpinned)

The repo has no dependency manifests. The docs tell readers to install packages without pinning versions:

- `docs/Azure-AI-Learning-Path-2026.md:487`: `pip install azure-ai-projects azure-identity` (unpinned)
- `docs/Azure-AI-Learning-Path-2026.md:1117`: `pip install azure-ai-projects azure-identity azure-search-documents azure-ai-evaluation` (unpinned)
- `docs/Azure-AI-Learning-Path-2026.md:1207`: `pip install agent-framework` (unpinned)
- `docs/Azure-AI-Learning-Path-2026.md:1565`: devcontainer `pip install -U uv` (floating)
- `docs/Phase-0-Python-Curriculum.md:2713`: `pip install httpx` (unpinned)
- `docs/Phase-0-Python-Curriculum.md:2714`: `pip install "openai>=1.0"` (lower bound only; allows future major versions)
- `docs/Phase-0-Python-Curriculum.md:2755`, `:2845`: `uv pip install httpx openai python-dotenv` (unpinned)
- `docs/Phase-0-Python-Curriculum.md:2985`: `uv pip install httpx` (unpinned)

The curriculum mentions a `requirements.txt` (lines 2739 and 3004), but the repo doesn't include one. Recommendation: publish a pinned or locked requirements file, such as `uv.lock`, for learners.

I couldn't check whether any of these versions are outdated, because no versions are pinned.

## 4. Security smells

- **Secrets:** none found. The long hex strings at `Azure-AI-Learning-Path-2026.md:171` and `:1459` are public AI Skills Navigator credential URLs, not secrets. I found no private keys, `sk-` keys or `KEY=` assignments.
- **`.gitignore`:** it already excludes `.env`, `.venv/`, `logs/` and `transcripts/`. It doesn't cover other credential patterns such as `*.pem`, `*.key` or `.env.*`.
- **Unpinned container images** in doc examples. Learners who copy them get unreproducible and unreviewed images:
  - `docs/Azure-AI-Learning-Path-2026.md:1725`: `mcr.microsoft.com/azure-cognitive-services/textanalytics/sentiment:latest`
  - `docs/Azure-AI-Learning-Path-2026.md:1803`: `ollama/ollama:latest`
  - `docs/Azure-AI-Learning-Path-2026.md:1763`: a `docker run` example. I did not check its image tag.
- **Broad permissions:** no `chmod 777` or wildcard IAM grants found.

## Summary

| Area | Result |
|---|---|
| TODO/FIXME | none |
| Tests | none exist |
| Dependencies | unpinned installs in the docs, no manifest |
| Security | no secrets; 2 `:latest` images; `.gitignore` could be broader |
