# Repository Audit

**Scope:** all tracked files. The repo is documentation only. It has two Markdown files in `docs/` and a `.gitignore`. It has no source code, manifests, CI config or containers.

## 1. TODO/FIXME comments

None. `grep -rnE "TODO|FIXME"` finds no matches outside the previous `AUDIT.md`.

## 2. Tests

There is no test suite and no test runner config, such as `pytest.ini`, `package.json` or a `Makefile`. I ran nothing. The curriculum docs describe Python exercises, but the repo contains none of that code.

## 3. Dependencies

There are no dependency manifests, such as `requirements.txt`, `pyproject.toml` or a lockfile. The docs show unpinned installs that learners will copy:

- `docs/Azure-AI-Learning-Path-2026.md:487`: `pip install azure-ai-projects azure-identity`
- `docs/Azure-AI-Learning-Path-2026.md:1117`: `pip install azure-ai-projects azure-identity azure-search-documents azure-ai-evaluation`
- `docs/Azure-AI-Learning-Path-2026.md:1207`: `pip install agent-framework`
- `docs/Azure-AI-Learning-Path-2026.md:1565`: `pip install -U uv`, in the devcontainer `postCreateCommand`

Recommendation: once code is added, pin versions in `pyproject.toml` or `requirements.txt` and commit a lockfile. The `azure-ai-*` packages change quickly.

## 4. Security smells

- **Secrets:** none found. I grepped for `sk-` keys, `AKIA` and private key headers. The only long hex strings are public Microsoft AI Skills Navigator credential URLs (`Azure-AI-Learning-Path-2026.md:171` and `:1459`).
- **`.gitignore`:** it covers `.env`, `.venv/`, `logs/` and `transcripts/`. It does not cover other common secret files, such as `*.pem`, `*.key`, `.azure/` or `*.tfstate`. Consider adding them.
- **Unpinned container image:** the devcontainer snippet at `Azure-AI-Learning-Path-2026.md:1559` uses `mcr.microsoft.com/devcontainers/python:3.12`. This is a floating tag with no digest.
  - The dev-container features `azure-cli:1` and `azure-dev/azd:0` are also floating.
- **Broad permissions:** none found. The docs recommend least-privilege RBAC and managed identity over API keys, for example at line 613.
- **Remote script execution:** none found. There is no `curl | sh`, `chmod 777` or `sudo` in the docs.

## Summary

| Area | Result |
|---|---|
| TODO/FIXME | 0 |
| Tests | none exist |
| Unpinned deps | 4 doc instructions |
| Secrets | none |
| Unpinned images | 1 (devcontainer snippet) |
