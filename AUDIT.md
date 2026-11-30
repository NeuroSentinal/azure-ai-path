# Repository Audit

**Scope:** all git-tracked files (4): `.gitignore`, `AUDIT.md`, `docs/Azure-AI-Learning-Path-2026.md` (1888 lines), `docs/Phase-0-Python-Curriculum.md` (4961 lines). This is a documentation-only repo with no code, manifests or CI.

## 1. TODO / FIXME comments

None. `grep -E "TODO|FIXME"` over the repo (excluding `.git`) matches nothing outside this file.

## 2. Tests

No test suite exists (no test files, `pytest.ini`, `package.json`, `Makefile`, or CI config). Nothing was run, so there are no failures to report.

Note: the Python curriculum contains exercise snippets, but they are not extracted into runnable files, so they are never verified. Typos in sample code or expected output would go unnoticed.

## 3. Dependencies (outdated / unpinned)

There are no manifests (`requirements.txt`, `pyproject.toml`, lockfile). The only dependency references are install commands in the docs, all unpinned:

| Location | Command |
|---|---|
| `docs/Azure-AI-Learning-Path-2026.md:487` | `pip install azure-ai-projects azure-identity` |
| `docs/Azure-AI-Learning-Path-2026.md:1117` | `pip install azure-ai-projects azure-identity azure-search-documents azure-ai-evaluation` |
| `docs/Azure-AI-Learning-Path-2026.md:1207` | `pip install agent-framework` |
| `docs/Azure-AI-Learning-Path-2026.md:1565` | `"postCreateCommand": "pip install -U uv"` |

- The Azure SDK packages change quickly (some are preview), so unpinned installs can break the lab instructions over time. Consider documenting tested versions or shipping a pinned `requirements.txt`.
- The devcontainer snippet (`:1560-1565`) uses the floating features `azure-cli:1` and `azd:0`.
- I did not check the latest upstream versions, so nothing is confirmed outdated.

## 4. Security smells

- **Secrets:** none found. I searched for key, token, password and private-key patterns, long hex strings and `sk-` prefixes. All hits were prose or teaching examples. For example, `secret = 7` at `docs/Phase-0-Python-Curriculum.md:851` is a number-guessing game.
- **Long identifiers in URLs:** `docs/Azure-AI-Learning-Path-2026.md:171` and `:1459` link to AI Skills Navigator credential IDs. They are public assessment links, not secrets.
- **Unpinned container image:** the devcontainer snippet at `docs/Azure-AI-Learning-Path-2026.md:1560` uses `mcr.microsoft.com/devcontainers/python:3.12`. It is a floating minor tag with no digest. It is documentation only, so the risk is low, but pinning a digest would make it reproducible.
- **Broad permissions / risky commands:** no `chmod`, `sudo` or `curl | sh` patterns found.
- **`.gitignore`:** it covers `.env`, `.venv/`, `__pycache__/`, `*.pyc`, `logs/`, `transcripts/` and `.DS_Store`. It does not cover other common secret files such as `*.pem`, `*.key` or `.env.*`, which matters because the curriculum teaches API-key handling. Consider adding them.
- **Working-tree permissions:** files are `664` and directories are setgid (`2775`), group-writable. This is a property of the checkout environment, not the repo content.

## Summary

| Area | Status |
|---|---|
| TODO/FIXME | None |
| Tests | None exist |
| Dependencies | Only unpinned `pip install` examples in docs |
| Security | No secrets. Minor: floating image tag, `.gitignore` could be broader |
