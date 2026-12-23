# VM-Nebula-Org `.github`

Organization-wide GitHub Enterprise community health defaults, issue & PR templates, reusable CI/CD security workflows, and engineering governance for **VM-Nebula-Org**.

## Contents

- **Org Profile:** [`profile/README.md`](profile/README.md)
- **Security & Community Defaults:** [`SECURITY.md`](SECURITY.md), [`CONTRIBUTING.md`](CONTRIBUTING.md), [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md)
- **Templates:** [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md), [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/), [`.github/release.yml`](.github/release.yml)
- **Governance & AI Guidance:** [`.github/CODEOWNERS`](.github/CODEOWNERS), [`.github/dependabot.yml`](.github/dependabot.yml), [`.github/copilot-instructions.md`](.github/copilot-instructions.md)
- **Reusable Enterprise Workflows (all commit-SHA pinned):**
  - `reusable-dependency-review.yml` — Enterprise Dependency Review PR gate
  - `reusable-cache-cleanup.yml` — Stale GitHub Actions cache pruning
  - `reusable-php-security.yml` — PHP/Laravel static security analysis & SARIF upload to Code Scanning
  - `reusable-build-attestation.yml` — SLSA Build Provenance Attestation for artifacts and container images
