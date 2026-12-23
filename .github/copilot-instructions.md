# VM-Nebula-Org Engineering & Security Standards

Follow these repository-wide standards across all VM-Nebula-Org projects:

1. **Secrets & Credentials:** Never hardcode API keys, tokens, passwords, private keys, or connection strings. Load all secrets from environment variables or a secret manager (e.g., GCP Secret Manager / GitHub Secrets). Never commit `.env`, `.env.local`, `.env.production`, `.pem`, `.p12`, `.key`, `.keystore`, or `.jks` files.
2. **Input Validation & SSRF Defense:** Validate and allowlist any user-controlled URLs, hostnames, or redirect targets before issuing server-side HTTP requests (`fetch`, `axios`, `curl`, `requests`, `httpx`). Block loopback, link-local (`169.254.169.254`), RFC1918 private networks, and non-HTTP(S) schemes unless explicitly pinned to a trusted internal origin.
3. **Authentication & Authorization:** Enforce authorization checks on every state-changing route and tenant-scoped query. Prefer parameterized queries and framework ORM bindings over raw string interpolation.
4. **GitHub Actions Security:**
   - Declare minimal explicit `permissions:` at the workflow or job level (default `contents: read`).
   - Pin all third-party Actions to full 40-character commit SHAs with a trailing version comment (`@<sha> # vX.Y.Z`).
   - Avoid interpolating untrusted event fields (`github.event.pull_request.title`, issue bodies, branch names) directly into `run:` shell commands; pass them through `env:`.
5. **Change Hygiene:** Keep PRs focused, include unit tests for bug and security fixes, and avoid unrelated refactors.
