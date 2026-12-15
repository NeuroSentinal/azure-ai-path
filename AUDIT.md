# Repository Audit

Scope: all tracked files. The repo contains only `.gitignore` and two Markdown docs in `docs/`:
- `docs/Azure-AI-Learning-Path-2026.md`
- `docs/Phase-0-Python-Curriculum.md`

It has no source code, manifests, CI config or Dockerfiles.

## 1. TODO/FIXME comments

None. A search for `TODO` and `FIXME` in the docs found no matches.

## 2. Tests

No test suite exists. There are no test files, `requirements.txt`, `pyproject.toml`, `package.json` or `Makefile`, so nothing was run. No failures to report.

## 3. Dependencies (outdated or unpinned)

The repo has no dependency manifests. The docs tell the reader to install packages without pinning versions:

| Location | Command | Note |
|---|---|---|
| `Azure-AI-Learning-Path-2026.md:487` | `pip install azure-ai-projects azure-identity` | unpinned |
| `Azure-AI-Learning-Path-2026.md:1117` | `pip install azure-ai-projects azure-identity azure-search-documents azure-ai-evaluation` | unpinned |
| `Azure-AI-Learning-Path-2026.md:1207` | `pip install agent-framework` | unpinned |
| `Azure-AI-Learning-Path-2026.md:1565` | `pip install -U uv` | unpinned, in a devcontainer `postCreateCommand` |
| `Phase-0-Python-Curriculum.md:2713` | `pip install httpx` | unpinned |
| `Phase-0-Python-Curriculum.md:2714` | `pip install "openai>=1.0"` | lower bound only |
| `Phase-0-Python-Curriculum.md:2755` and `:2845` | `uv pip install httpx openai python-dotenv` | unpinned |

Recommendation: if these become real projects, commit a pinned `requirements.txt` or a `uv.lock`.

## 4. Security smells

- **Secrets:** none found. I searched for common key patterns (`sk-…`, `AKIA…`, long base64 strings, private key headers). `.gitignore` excludes `.env`, `.venv/` and `logs/`.
- **Unpinned container images (in doc examples):**
  - `Azure-AI-Learning-Path-2026.md:1725` uses `mcr.microsoft.com/azure-cognitive-services/textanalytics/sentiment:latest` in a Kubernetes manifest.
  - `Azure-AI-Learning-Path-2026.md:1764` uses the same image with `:latest` in a `docker run` command.
  - `Azure-AI-Learning-Path-2026.md:1803` uses `ollama/ollama:latest`.
  - Recommendation: pin a version tag or digest.
- **Broad permissions:** no `chmod 777`, `curl | sh` or wildcard grants found.
- **Other:** `.gitignore` does not list `*.pem`, `*.key` or `.env.*`, so variants such as `.env.local` would not be ignored. Consider adding them.
- **Privacy:** the doc names an employer tenant ("HYLIFE") and the author's personal context. Review this before making the repo public.
