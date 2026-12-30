# Repository Audit

Scope: all tracked files (`.gitignore`, `docs/*.md`). The repo contains documentation only, no source code.

## 1. TODO/FIXME comments

None found. A case-insensitive search for `TODO`, `FIXME`, `XXX` and `HACK` across the repo returned no matches.

## 2. Tests

No test suite exists. There are no test files, `requirements.txt`, `pyproject.toml`, `Makefile`, CI config or Dockerfile, so I ran nothing. No failures to report.

## 3. Dependencies (unpinned or outdated)

There are no manifest or lock files. The docs instruct readers to install packages with no version pins:

| Location | Command |
|---|---|
| `docs/Azure-AI-Learning-Path-2026.md:487` | `pip install azure-ai-projects azure-identity` |
| `docs/Azure-AI-Learning-Path-2026.md:1117` | `pip install azure-ai-projects azure-identity azure-search-documents azure-ai-evaluation` |
| `docs/Azure-AI-Learning-Path-2026.md:1207` | `pip install agent-framework` |
| `docs/Azure-AI-Learning-Path-2026.md:1565` | `pip install -U uv` (in devcontainer `postCreateCommand`) |

Recommendations:
- Add a `requirements.txt` or `pyproject.toml` with a lock file (for example `uv lock`), so lab environments are reproducible.
- I did not check whether any of these packages are outdated. The repo pins no versions, so there is nothing to compare against.

## 4. Security smells

- **Secrets:** none found. I grepped for API-key patterns (`sk-...`, `AKIA...`) and for private key blocks and found none. `.gitignore` excludes `.env`, `.venv/`, `logs/` and `transcripts/`. The docs also warn against committing `.env` (`Azure-AI-Learning-Path-2026.md:130`).
- **Unpinned container images** in the example manifests and commands:
  - `docs/Azure-AI-Learning-Path-2026.md:1725`: `mcr.microsoft.com/azure-cognitive-services/textanalytics/sentiment:latest`
  - `docs/Azure-AI-Learning-Path-2026.md:1764`: the same image, `:latest`, in a `docker run` command.
  - `docs/Azure-AI-Learning-Path-2026.md:1803`: `ollama/ollama:latest`
  - Line 1705 says `:latest` is acceptable for labs. Pin exact tags, or digests, if anyone reuses these outside a lab.
- **Broad permissions:** no `chmod 777`, privileged containers or wildcard IAM roles found. I did not review the Kubernetes examples around lines 1705–1810 for `securityContext` or resource limits. Add them if the manifests are used beyond labs.
- **Personal data:** `docs/Azure-AI-Learning-Path-2026.md:61` names an employer tenant ("HYLIFE"). It is not a secret, but consider removing it if the repo is public.
