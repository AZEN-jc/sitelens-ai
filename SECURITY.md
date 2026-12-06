# Security Policy

## Scope & Design Model

SiteLens AI is designed as a **local, single-user analysis tool** bound to `127.0.0.1` without an authentication layer. It must **not** be exposed directly to untrusted networks or deployed as a multi-tenant public service without adding authentication, rate limiting, and network isolation.

### Built-in Guardrails

- **Target Validation & SSRF Defense** (`backend/app/security.py`): Only public `http://` and `https://` targets are permitted. URL userinfo, loopback, private, link-local, multicast, and reserved IP ranges are rejected. DNS resolution is pinned to validated public IPs for the connection, and every HTTP redirect hop (max 5) is re-validated. Environment proxies are disabled (`trust_env=False`) on the scanner path.
- **Resource Bounds**: Scanner requests use ordinary `GET` only, with a 30-second timeout and a 5 MiB maximum response body size.
- **Data Minimization**: Query strings and URL fragments are stripped before persistence; full HTML bodies are kept only in memory during detection and never saved to SQLite.
- **AI Secret Handling** (`backend/app/ai_service.py`): Configured API keys live strictly in backend process memory, are never returned over `/api/ai/config`, and are redacted if echoed by a model response. Note that user-configured AI `base_url` values intentionally allow local/private LLM endpoints (e.g., Ollama on `127.0.0.1`) and are isolated from the website scanner path.
- **XSS Prevention**: Untrusted scanned metadata and AI responses are rendered using Vue text interpolation (`{{ ... }}`) rather than `v-html`, and exported HTML reports escape all dynamic strings with `html.escape`.

## Reporting a Vulnerability

If you discover a security vulnerability (such as an SSRF bypass, XSS vector in exported HTML reports, or secret leakage):

1. Please do **not** open a public issue with exploit details before a fix is available.
2. Contact the maintainer via GitHub security advisories (if enabled on the repository) or reach out to `azen07508@gmail.com` with reproduction steps and impact details.
