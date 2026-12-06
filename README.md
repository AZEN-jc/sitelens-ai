# SiteLens AI

[English](README.md) · [简体中文](README.zh-CN.md)

[![CI](https://github.com/AZEN-jc/sitelens-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/AZEN-jc/sitelens-ai/actions/workflows/ci.yml)
[![License: GPL v3+](https://img.shields.io/badge/License-GPLv3%2B-blue.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-blue.svg)](pyproject.toml)
[![Vue 3](https://img.shields.io/badge/Frontend-Vue%203%20%2B%20TypeScript-42b883.svg)](frontend/package.json)

An evidence-based, local-first website technology stack analyzer. Every detected technology is backed by the exact HTTP response signals that matched; optional AI integration explains the structured evidence without inventing detections.

Runs locally on `127.0.0.1` — no cloud backend, no account system, and no full page HTML stored on disk.

---

## Features

- **Traceable Fingerprinting**: Fetches public HTTP(S) responses with an ordinary `GET` request and evaluates 61 self-authored JSON rules (`backend/fingerprints/technologies.json`), recording signal source, matched text, evidence kind (`direct` / `indirect`), and rule weight.
- **Local History & Comparison**: Persists scan summaries, detected technologies, and matched evidence in local SQLite (`data/sitelens.sqlite`) and compares two scans (`newly_observed`, `not_observed_now`, `evidence_changed`, `unchanged`).
- **Self-Contained Reports**: Exports standalone printable HTML reports and structured JSON reports.
- **Optional AI Explanations**: Connects to any OpenAI-compatible Chat Completions endpoint (`Settings`) to explain already-detected structured evidence after explicit payload confirmation.
- **Zero-Dependency Offline Demo**: Includes a stdlib-only offline demo server (`scripts/serve-offline.py`) backed by pre-packaged demo data (`demo/`).

## Quick Start

### Prerequisites

- Python `>=3.11` (recommended with [`uv`](https://docs.astral.sh/uv/))
- Node.js `>=22.22.2 <23 || >=24.15.0` and `pnpm` `11.x`

### Install & Run

```sh
uv sync --all-extras
cd frontend && pnpm install --frozen-lockfile && cd ..
./scripts/start.sh
```

`./scripts/start.sh` builds the frontend if needed, seeds demo records into local SQLite, opens `http://127.0.0.1:8000`, and starts the FastAPI server bound to `127.0.0.1`.

### Zero-Dependency Offline Demo

If you only want to preview the UI, evidence views, scan comparison, and HTML/JSON report export without installing Python/Node dependencies or making network requests:

```sh
python3 scripts/serve-offline.py
```

Open `http://127.0.0.1:8010` (requires Python 3 standard library only).

## Verification

Run the full backend + frontend check suite (`pytest`, `ruff`, `vitest`, `vue-tsc`, and production `vite build`):

```sh
./scripts/verify-all.sh
```

## Security & Scope Boundaries

- **Public GET Only**: No vulnerability probing, credential fuzzing, or dynamic headless browser execution. Bare hostnames automatically default to `https://`.
- **SSRF Mitigations**: Rejects URL userinfo, loopback, private, and reserved IP ranges. Connections are pinned to the validated public IP while preserving the original `Host` and TLS SNI, and every redirect hop (max 5) is re-validated. Scanning requests bypass environment proxies (`trust_env=False`), enforce a 30s timeout, and cap response bodies at 5 MiB.
- **Memory-Only AI Keys**: AI API keys are kept strictly in backend process memory, never written to SQLite or returned via status endpoints, and echoed keys are redacted from saved AI output.
- **Data Minimization**: Query strings and URL fragments are stripped before storing URLs, and raw HTML is discarded after matching.
- **Single-User Local Service**: The server has no authentication and binds exclusively to `127.0.0.1`. Do not expose it directly on untrusted or shared networks. See [SECURITY.md](SECURITY.md) for details.

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [API Reference](docs/API.md)
- [System Diagrams](docs/DIAGRAMS.md)
- [Tech Selection & License Rationale](docs/TECH_SELECTION.md)
- [Third-Party Notices](THIRD_PARTY_NOTICES.md)
- [Contributing Guide](CONTRIBUTING.md)

## License

Licensed under **GPL-3.0-or-later**. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
