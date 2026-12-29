# Repository Audit

**Scope:** all tracked files (`.gitignore`, `docs/*.md`). The repo is documentation only: two Markdown study guides, with no source code, manifests, CI or container files.

| File | Lines |
|---|---|
| `docs/Azure-AI-Learning-Path-2026.md` | 1888 |
| `docs/Phase-0-Python-Curriculum.md` | 4961 |

## 1. TODO / FIXME comments

None. I searched for `TODO`, `FIXME`, `XXX` and `HACK` in all files and found no matches.

## 2. Tests

There is no test suite: no test files, no `pytest`/`package.json`/`Makefile`, and no CI config. I ran nothing, so there are no failures to report.

The Python snippets in `docs/Phase-0-Python-Curriculum.md` are embedded in prose. Nothing checks that they run or that their stated output is correct.

## 3. Dependencies (outdated or unpinned)

The repo has no dependency manifest. Install commands appear only inside the docs, and none of them pin versions:

| Location | Command | Note |
|---|---|---|
| `docs/Azure-AI-Learning-Path-2026.md:487` | `pip install azure-ai-projects azure-identity` | unpinned |
| `docs/Azure-AI-Learning-Path-2026.md:1117` | `pip install azure-ai-projects azure-identity azure-search-documents azure-ai-evaluation` | unpinned |
| `docs/Azure-AI-Learning-Path-2026.md:1207` | `pip install agent-framework` | unpinned; the text says 1.0 GA on 2026-04-03 |
| `docs/Azure-AI-Learning-Path-2026.md:1565` | `pip install -U uv` | unpinned, always upgrades |
| `docs/Phase-0-Python-Curriculum.md:2713` | `pip install httpx` | unpinned |
| `docs/Phase-0-Python-Curriculum.md:2714` | `pip install "openai>=1.0"` | lower bound only |
| `docs/Phase-0-Python-Curriculum.md:2755`, `:2845`, `:2985` | `uv pip install httpx openai python-dotenv` | unpinned |

- The Phase-0 guide does teach `pip freeze > requirements.txt` (around line 2721). The repo has no such file, so the labs aren't reproducible as written.
- Azure SDK packages change quickly, and some of them (such as `azure-ai-projects`) have breaking changes between versions. Pin tested versions in a `requirements.txt` or `uv.lock`.
- I did not check the registries for newer releases, so I can't say which of these are outdated.

## 4. Security smells

- **No secrets found.** I scanned for key, token and private-key patterns and long random strings.
  - `api_key="ollama"` (`Azure-AI-Learning-Path-2026.md:1856`) is a placeholder for a local Ollama server.
  - `api_key="not-needed"` (`Phase-0-Python-Curriculum.md:4959`) is also a placeholder.
  - `secret = 7` is a number-guessing exercise.
  - The long hex strings at `Azure-AI-Learning-Path-2026.md:171` and `:1459` are public AI Skills Navigator credential URLs, not secrets.
- **Unpinned container image** at `Azure-AI-Learning-Path-2026.md:1763-1768`. It uses `mcr.microsoft.com/azure-cognitive-services/textanalytics/sentiment:latest`. Pin a version tag or a digest.
- **Key on the command line** in the same snippet (`ApiKey=<key>`). It is a placeholder, but this pattern leaks the key into shell history and process listings. Prefer an env var or an env file, or Entra auth.
- **Broad permissions:** none found. The RBAC guidance in the docs recommends least privilege (see around lines 613 and 920).
- **`.gitignore`** covers `.env`, `.venv/`, `logs/` and `transcripts/`, which is good. It doesn't cover other credential files such as `*.pem`, `*.key` or `.azure/`.

## Other observations

- The previous `AUDIT.md` was stale. It described each doc as about 470 lines, but they are 1888 and 4961 lines.

## Recommended actions

1. Pin the `:latest` image tag.
2. Add a `requirements.txt` or `uv.lock` with tested versions and pin the `pip install` examples.
3. Extend `.gitignore` with `*.pem`, `*.key` and `.azure/`.
4. Optionally add a CI job that extracts and runs the Python snippets, plus a Markdown link check.
