# Repository Audit

Scope: all tracked files (`.gitignore`, `docs/*.md`). The repo is documentation-only.

## 1. TODO/FIXME comments

None found. A case-insensitive search for `TODO` and `FIXME` across the repo returned no matches outside the previous version of this file.

## 2. Tests

No test suite exists. There are no test files, test config, Makefile or CI config. No tests were run.

## 3. Dependencies

No dependency manifests exist (`requirements.txt`, `pyproject.toml`, `package.json` and so on). Nothing can be outdated or unpinned.

The Phase 0 curriculum does tell the reader to create virtual environments and install packages. When code is added, pin versions in a lockfile or `requirements.txt`.

Install commands found in the docs:
- `docs/Phase-0-Python-Curriculum.md:2672:**Why virtual environments exist.** Python installs packages globally by default. Two projects needing different versions of the same library will fight. A *v
- `docs/Phase-0-Python-Curriculum.md:2713:pip install httpx`
- `docs/Phase-0-Python-Curriculum.md:2714:pip install "openai>=1.0" python-dotenv`
- `docs/Phase-0-Python-Curriculum.md:2739:pip install -r requirements.txt`
- `docs/Phase-0-Python-Curriculum.md:2755:uv pip install httpx openai python-dotenv`
- `docs/Phase-0-Python-Curriculum.md:2756:uv pip install -r requirements.txt`
- `docs/Phase-0-Python-Curriculum.md:2845:uv pip install httpx openai python-dotenv`
- `docs/Phase-0-Python-Curriculum.md:2985:uv pip install httpx`
- `docs/Phase-0-Python-Curriculum.md:3004:	. .venv/bin/activate && uv pip install -r requirements.txt`
- `docs/Azure-AI-Learning-Path-2026.md:47:- [ ] Homebrew toolchain: `brew install python@3.12 uv git azure-cli`, then `brew tap azure/azd && brew install azd``
- `docs/Azure-AI-Learning-Path-2026.md:49:- [ ] Foundry Local working: `brew tap microsoft/foundrylocal && brew install foundrylocal`, then `foundry model list` and `foundry chat phi-4-mini` *(June-20
- `docs/Azure-AI-Learning-Path-2026.md:66:brew install gh`
- `docs/Azure-AI-Learning-Path-2026.md:296:   brew update && brew install azure-cli`
- `docs/Azure-AI-Learning-Path-2026.md:487:pip install azure-ai-projects azure-identity`
- `docs/Azure-AI-Learning-Path-2026.md:1117:   pip install azure-ai-projects azure-identity azure-search-documents azure-ai-evaluation`
- `docs/Azure-AI-Learning-Path-2026.md:1207:**Microsoft Agent Framework (MAF)** went **1.0 GA on April 3, 2026** (`pip install agent-framework`). It is the *code-first* counterpart to Foundry Agent Se
- `docs/Azure-AI-Learning-Path-2026.md:1565:  "postCreateCommand": "pip install -U uv"`
- `docs/Azure-AI-Learning-Path-2026.md:1846:(Intel-Mac fallback: `brew install ollama` — identical OpenAI-compatible surface.)`

## 4. Security smells

- Secrets: no API keys, tokens, private keys or passwords were found in tracked files. The only matches for "token", "secret" and "key" are prose, such as LLM token-cost exercises.
- `.gitignore` excludes `.env`, `.venv/`, `logs/` and `transcripts/`, which is good practice.
- Permissions: no `chmod`, sudo or broad-permission instructions were found.
- Containers: no Dockerfiles or compose files exist, so there are no unpinned images.

## Summary

There are no findings that need action. Revisit this audit when code, dependencies or CI are added.
