# Repository Audit

Scope: all tracked files (`.gitignore`, `docs/Azure-AI-Learning-Path-2026.md`, `docs/Phase-0-Python-Curriculum.md`). The repo is documentation only: no source code, manifests, CI, or containers.

## 1. TODO / FIXME comments

None found. A case-sensitive search for `TODO` and `FIXME` across the repo (excluding `.git`) returned no matches.

## 2. Tests

No test suite exists. There is no `tests/` directory, no `pytest`/`package.json`/`Makefile` config, and no CI workflow. Nothing was run, so there are no failures to report.

## 3. Dependencies

There are no manifest or lock files (`requirements.txt`, `pyproject.toml`, etc.). The docs do tell readers to install packages, and most of those instructions are unpinned:

| Location | Command | Note |
|---|---|---|
| Learning-Path:487 | `pip install azure-ai-projects azure-identity` | unpinned |
| Learning-Path:1117 | `pip install azure-ai-projects azure-identity azure-search-documents azure-ai-evaluation` | unpinned; these SDKs change quickly |
| Learning-Path:1207 | `pip install agent-framework` | unpinned |
| Learning-Path:1565 | `"postCreateCommand": "pip install -U uv"` | devcontainer snippet; always pulls latest |
| Phase-0:2713 | `pip install httpx` | unpinned |
| Phase-0:2714 | `pip install "openai>=1.0"` | lower bound only |
| Phase-0:2755, 2845, 2985 | `uv pip install httpx openai python-dotenv` | unpinned |

The docs do recommend `pip freeze > requirements.txt` (Phase-0:2721, 2852). Readers' projects will be reproducible only if they do that. I did not check upstream versions, because the repo has no concrete dependency list to compare against.

## 4. Security smells

- No secrets found. I grepped for API keys, `sk-` strings, private-key blocks, `AccountKey` and long hex tokens. The only long hex strings are Microsoft Skills Navigator assessment URLs, which are public.
- `.gitignore` excludes `.env`, `.venv/`, `logs/` and `transcripts/`. It does not exclude `*.pem`, `*.key`, `.azure/` or `.env.*` variants. Consider adding them, since the curriculum tells readers to keep secrets in `.env`.
- No Dockerfiles. The devcontainer snippet (Learning-Path:~1560) uses `mcr.microsoft.com/devcontainers/python:3.12`, which is a minor-version tag and not a digest. Its features (`azure-cli:1`, `azd:0`) are floating major versions. This is acceptable for a learning environment, but not reproducible.
- No broad permissions found: no `chmod 777`, no overly broad role assignments or `0.0.0.0` bindings. The docs recommend least-privilege RBAC and managed identity over keys.

## Summary

Nothing is actionable at the code level. Recommended follow-ups:
1. Add a pinned `requirements.txt` if any code is added.
2. Extend `.gitignore` for key and cert files and `.env.*`.
3. Pin versions in the doc install commands, or note that they are illustrative.
