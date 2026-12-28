# Security Policy

**Senku.exe** enforces defense-in-depth security across all open-source tools, reusable GitHub Actions, web assets, and research codebases.

## Security Architecture

- **Zero-dependency core packages** (`dependencies = []`) minimize transitive supply-chain attack surface.
- **GitHub Secret Scanning & Push Protection** enabled across organization repositories.
- **Dependabot Alerts & Automated Security Updates** enabled across repositories with weekly Actions update schedules.
- **Private Vulnerability Reporting** enabled on every repository for confidential disclosure.
- **Branch Protection Rulesets (`protect-main`)** prevent deletion and non-fast-forward force-pushes on `main`.
- **SHA-pinned reusable workflows** with explicit least-privilege `permissions:` and `timeout-minutes:`.
- **Automated Static Security & Provenance Gates** via `reusable-security.yml`, `senku-kit`, `lock-audit`, and `policy-gate` (AST checks, workflow injection lint, secret scanning, and deterministic CycloneDX SBOM + SHA-256 manifests).

## Supported Versions

Only the latest tagged release on the `main` branch of each repository receives security updates:

| Repository | Supported Version | Domain |
| :--- | :--- | :--- |
| `senku-kit` | Latest release (`>= 0.1.x`) | Platform & Security |
| `lock-audit` | Latest release (`>= 0.1.x`) | Platform & Security |
| `policy-gate` | Latest release (`>= 0.1.x`) | Platform & Security |
| `quantum-lint` | Latest release (`>= 0.1.x`) | Quantum & Scientific |
| `tensor-forge` | Latest release (`>= 0.1.x`) | Quantum & Scientific |
| `spec-diff` | Latest release (`>= 0.5.x`) | Quantum & Scientific |
| `bayesian-watch` | Latest release (`>= 0.1.x`) | Quantum & Scientific |
| `prompt-firewall` | Latest release (`>= 0.1.x`) | AI Safety & Audit |
| `eval-ledger` | Latest release (`>= 0.7.x`) | AI Safety & Audit |
| `mem-witness` | Latest release (`>= 0.1.x`) | AI Safety & Audit |
| `secret-sentry` | Latest release (`>= 0.1.x`) | AI Safety & Audit |
| `env-doctor` | Latest release (`>= 0.5.x`) | CI & Observability |
| `log-prism` | Latest release (`>= 0.5.x`) | CI & Observability |
| `chrono-guard` | Latest release (`>= 0.1.x`) | CI & Observability |
| `ast-xray` | Latest release (`>= 0.1.x`) | CI & Observability |
| `dag-smith` | Latest release (`>= 0.1.x`) | Algorithms & Systems |
| `schema-oracle` | Latest release (`>= 0.1.x`) | Algorithms & Systems |
| `graph-pulse` | Latest release (`>= 0.1.x`) | Algorithms & Systems |
| `rate-sim` | Latest release (`>= 0.1.x`) | Algorithms & Systems |

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Use either of these private channels:

1. **GitHub Private Vulnerability Reporting (preferred):** Open the affected repository's **Security** tab and click **Report a vulnerability**.
2. **Email:** **subratsahu195@gmail.com**

Include:

- The affected repository and version/commit SHA
- A clear description of the issue and potential impact
- Minimal reproduction steps or proof-of-concept

## Response Timeline

- **Acknowledgment:** Within **72 hours**
- **Triage & status update:** Within **7 days**
- **Fix & coordinated disclosure:** Prioritized by severity once confirmed; reporters will be credited in the release notes unless they prefer to remain anonymous.

## Scope & Safe Harbor

Good-faith security research performed against Senku.exe open-source repositories without impacting third-party users or services is welcomed.
