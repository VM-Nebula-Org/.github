# Contributing to VM-Nebula-Org

Thank you for contributing to VM Nebula repositories.

## Workflow

1. Create a focused branch from `main` using a descriptive prefix (`feat/`, `fix/`, `sec/`, `chore/`, `docs/`).
2. Keep pull requests small, single-purpose, and reversible.
3. Run the repository's local verification suite (lint, typecheck, unit tests) before opening a PR.
4. Fill out the Pull Request template completely, including verification evidence and rollback notes for production-impacting changes.

## Security & Quality Gates

All `VM-Nebula-Org` repositories enforce GitHub Enterprise security controls:

- **Secret Scanning & Push Protection:** Never commit credentials, `.env` files, private keys (`.pem`, `.p12`, `.key`, `.keystore`, `.jks`), or service account JSON files.
- **Code Scanning (CodeQL Extended):** Pull requests must not introduce new High or Critical security alerts.
- **Dependency Review & Dependabot:** Avoid introducing dependencies with known High/Critical CVEs; keep lockfiles in sync.
- **GitHub Actions Supply Chain:** Pin third-party GitHub Actions to full 40-character commit SHAs with version comments (e.g., `@<sha> # v4.2.2`), and grant minimal `permissions:` per workflow.

## Commit & Merge Conventions

- Repositories default to **Squash and Merge** using the PR title and body (`PR_TITLE` / `PR_BODY`).
- Use clear imperative PR titles (Conventional Commits style recommended, e.g., `fix(api): validate webhook target URL`).
