# Repository Audit

Scope: all tracked files. The repo holds only Markdown docs and a `.gitignore`.
No source code, manifests or lockfiles exist.

| File | Lines |
|---|---|
| `.gitignore` | 6 |
| `docs/Azure-AI-Learning-Path-2026.md` | 1888 |
| `docs/Phase-0-Python-Curriculum.md` | 4961 |

## 1. TODO/FIXME comments

None. `grep -rnE "TODO|FIXME"` over the repo finds no matches outside this
file.

## 2. Tests

No test suite exists. There are no test files, no `pytest`/`tox` config, no
`Makefile` and no CI config, so nothing was run. The Python snippets in the
curriculum are inline and not executed by anything.

## 3. Dependencies (outdated / unpinned)

There is no `requirements.txt`, `pyproject.toml` or lockfile. The docs tell
readers to install packages with no version pins:

- `docs/Azure-AI-Learning-Path-2026.md:487`: `pip install azure-ai-projects azure-identity`
- `docs/Azure-AI-Learning-Path-2026.md:1117`: `pip install azure-ai-projects azure-identity azure-search-documents azure-ai-evaluation`
- `docs/Azure-AI-Learning-Path-2026.md:1207`: `pip install agent-framework`
- `docs/Azure-AI-Learning-Path-2026.md:1565`: `"postCreateCommand": "pip install -U uv"` (devcontainer, unpinned and always upgrading)

Recommendation: pin versions, or add a `requirements.txt` or `uv.lock` for the
labs. Some of these Azure SDKs have had breaking changes between releases.
Whether any of them is outdated was not checked against a package index.

## 4. Security smells

**Secrets in files:** none found. The matches were placeholders
(`<language-resource-key>`, `ApiKey=<key>`), empty values, or dummy values
(`MODEL_API_KEY=not-needed-for-local`, `api_key="ollama"` at
`Azure-AI-Learning-Path-2026.md:1856`). `.gitignore` excludes `.env`,
`.venv/`, `logs/` and `transcripts/`.

**Unpinned container images** (the `:latest` tag in the example manifests):
- `docs/Azure-AI-Learning-Path-2026.md:1725`: `mcr.microsoft.com/azure-cognitive-services/textanalytics/sentiment:latest`
- `docs/Azure-AI-Learning-Path-2026.md:1764`: the same image in a `docker run` example
- `docs/Azure-AI-Learning-Path-2026.md:1803`: `ollama/ollama:latest`

Line 1705 says to pin exact tags but then accepts `:latest` for labs. Consider
pinning tags or digests, since the example is meant to be copied.

**Secret handling in examples:**
- Lines 1701-1702: `kubectl create secret --from-literal=apikey='...'` puts the key in shell history. Prefer `--from-file` or an env-var or stdin approach.
- Line 1767: `ApiKey=<key>` is passed on the `docker run` command line, so it is visible in the process list and history.

**Broad permissions:** none found. The docs contain no `privileged`,
`hostPath`, `hostNetwork`, `cluster-admin`, `chmod 777` or `curl | sh`. The
example Deployments do not set a `securityContext` (`runAsNonRoot`,
`readOnlyRootFilesystem`, dropped capabilities). Adding one is a hardening
suggestion.

## Summary

| Area | Status |
|---|---|
| TODO/FIXME | None |
| Tests | None exist |
| Dependencies | 4 unpinned install commands, no manifest |
| Secrets | None committed |
| Images | 3 `:latest` references |
| Other | Example pods have no `securityContext` |
