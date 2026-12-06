# Contributing to SiteLens AI

Thank you for your interest in contributing to **SiteLens AI**!

## Development Setup

```sh
uv sync --all-extras
cd frontend && pnpm install --frozen-lockfile && cd ..
```

Run the backend and frontend development servers separately, or build and launch locally:

```sh
./scripts/start.sh
```

## Verification Before Opening a PR

All pull requests should pass the full check script:

```sh
./scripts/verify-all.sh
```

This runs:
1. Backend unit/API tests (`pytest -q`)
2. Backend lint (`ruff check backend tests`)
3. Frontend unit tests (`pnpm test`)
4. Frontend type-checking and production build (`pnpm build`)

If you modify `frontend/` or `backend/app/report.py` and want the zero-dependency offline demo (`demo/`) to stay up to date, rebuild the frontend and update `demo/report.py` and `demo/site.zip` accordingly.

## Adding or Updating Fingerprint Rules

Fingerprint rules live in [`backend/fingerprints/technologies.json`](backend/fingerprints/technologies.json) and are written natively for this project.

1. Keep rules anchored to observable public signals (`headers`, `meta`, `scripts`, `styles`, `html`).
2. Assign `kind: "direct"` only to authoritative identifiers (e.g., `Server`, `X-Powered-By`, explicit `meta[name=generator]`); use `kind: "indirect"` for path naming or DOM heuristics.
3. **License hygiene**: Do not copy fingerprint files, regexes, or icons from GPL-2.0-only or proprietary rulebases without verifying license compatibility and updating [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
4. Add unit tests in `tests/backend/test_detector.py` or `tests/backend/test_demo_sites.py` covering both matches and non-matches to guard against false positives.

## Non-Negotiable Architecture & Security Rules

See [`AGENTS.md`](AGENTS.md) for the full list of project constraints:
- Never add vulnerability probing, authentication bypass, or private-network scanning.
- Keep redirect revalidation and pinned-IP transport intact, with `trust_env=False` for target scans.
- Never persist page HTML or AI API keys to SQLite or logs.
- Never render untrusted website content or AI output via Vue `v-html`.
