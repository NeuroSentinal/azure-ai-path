# Repository Audit

Scope: all tracked files (`.gitignore`, `docs/Azure-AI-Learning-Path-2026.md`,
`docs/Phase-0-Python-Curriculum.md`, this file). The repo is documentation only:
no source code, manifests, lockfiles, Dockerfiles or CI config.

## 1. TODO / FIXME comments

None found. A case-sensitive search for `TODO` and `FIXME` across the repo
(excluding `.git`) matched nothing outside the previous AUDIT.md.

## 2. Tests

No test suite exists: no test files, no `pytest`/`tox`/`package.json`/`Makefile`
configuration. Nothing was run, so there are no failures to report.
(`docs/Phase-0-Python-Curriculum.md` describes exercises, but the repo holds no
runnable code.)

## 3. Dependencies: outdated or unpinned

No manifests exist, so this covers only install commands embedded in the docs.

| Location | Finding |
|---|---|
| `docs/Azure-AI-Learning-Path-2026.md:487` | `pip install azure-ai-projects azure-identity` is unpinned |
| `docs/Azure-AI-Learning-Path-2026.md:1117` | The same install plus `azure-search-documents azure-ai-evaluation`, unpinned |
| `docs/Azure-AI-Learning-Path-2026.md:1207` | `pip install agent-framework` is unpinned |
| `docs/Azure-AI-Learning-Path-2026.md:1565` | The devcontainer `postCreateCommand` runs `pip install -U uv`, which floats to the latest version |
| `docs/Phase-0-Python-Curriculum.md:2713,2755,2845,2985` | `httpx`, `openai`, `python-dotenv` are unpinned. Line 2714 uses `openai>=1.0`, which has no upper bound |
| `docs/Phase-0-Python-Curriculum.md:2852` | `uv pip freeze > requirements.txt` is the correct pinning approach, but no `requirements.txt` is committed |

The docs do not state versions to compare against, so I could not judge whether
anything is outdated. The 2026 SDKs (azure-ai-projects, agent-framework) change
quickly, so pinning matters more for them.

## 4. Security smells

- **Secrets:** none found. No API keys, tokens, private keys or `sk-` strings.
  `.gitignore` excludes `.env`, `.venv/`, `logs/` and `transcripts/`, which is
  good. The docs only use placeholders such as `ApiKey=<key>`.
- **Unpinned container images** (in the docs' sample manifests):
  - `docs/Azure-AI-Learning-Path-2026.md:1725`:
    `mcr.microsoft.com/azure-cognitive-services/textanalytics/sentiment:latest`
  - `docs/Azure-AI-Learning-Path-2026.md:1803`: `ollama/ollama:latest`
  - Line 1763 has a `docker run` example. Check that it also pins a tag or digest.
  - Recommendation: pin a version tag or, better, a digest.
- **Broad permissions:** no `chmod 777`, wildcard RBAC or `curl | sh`
  patterns found. The docs recommend managed identity and RBAC over keys, and
  advise disabling local auth.
- **Note:** the docs mention running Azure Cognitive Services containers with an
  `ApiKey` on the command line or in a manifest. Readers should put it in a
  Kubernetes Secret rather than inline.

## Summary

Low risk. The only actionable items are the unpinned `:latest` images, the
unpinned pip installs in the docs, and the missing tests and manifests if code is
added later.
