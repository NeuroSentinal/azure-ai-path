# Repository Audit

Scope: tracked files (`.gitignore`, two Markdown docs under `docs/`). No source code, manifests, or CI config.

## 1. TODO / FIXME comments

None found (`grep -rnE "TODO|FIXME"` outside `.git` matches nothing in the docs).

## 2. Tests

No test suite exists (no test files, no pytest/npm/make config). Nothing was run.

## 3. Dependencies

No dependency manifests (`requirements.txt`, `pyproject.toml`, `package.json`, lockfiles) exist, so nothing can be judged outdated.
Unpinned references inside the docs:
- `docs/Azure-AI-Learning-Path-2026.md:1725` and `:1764`: `mcr.microsoft.com/azure-cognitive-services/textanalytics/sentiment:latest`
- `docs/Azure-AI-Learning-Path-2026.md:1803`: `ollama/ollama:latest`
- Line 1705 explicitly says to pin exact tags but tolerates `:latest` for labs.

## 4. Security smells

- No real secrets found. Matches are placeholders (`<language-resource-key>`, `ApiKey=<key>`, `MODEL_API_KEY=not-needed-for-local`, `api_key="ollama"`) or an unrelated variable (`secret = 7`, a number-guessing exercise).
- `.gitignore` excludes `.env`, `.venv/`, `logs/` and `transcripts/`, which is good. `.env.example` is only created by a doc snippet.
- Unpinned container images: see section 3. The example Kubernetes manifests in the docs (around lines 1700-1810) don't show a `securityContext` (non-root, read-only filesystem, dropped capabilities) or resource limits. Check this before copying them beyond a lab.
- The docs create secrets with `kubectl create secret --from-literal`. This puts keys in shell history. Prefer `--from-file` or a secrets manager.
- No `chmod 777` or private key blocks found.
