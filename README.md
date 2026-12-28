# Senku.exe — Organization Hub, Reusable Workflows & Governance (`.github`)

[![Validate Org Files](https://github.com/Senku-exe/.github/actions/workflows/validate.yml/badge.svg)](https://github.com/Senku-exe/.github/actions/workflows/validate.yml)
[![Portal](https://img.shields.io/badge/Portal-senku--exe.github.io-38bdf8?style=flat-square)](https://senku-exe.github.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-34d399?style=flat-square)](LICENSE)

This repository is the **control plane** for [Senku.exe](https://github.com/Senku-exe): organization profile, machine-readable tool catalog, community health documents, security policy, SHA-pinned reusable GitHub Actions workflows, and validation automation inherited across all 19+ repositories.

## Contents

| File / Directory | Purpose |
| :--- | :--- |
| [`profile/README.md`](profile/README.md) | Public GitHub Organization landing page. |
| [`CATALOG.json`](CATALOG.json) | Single-source-of-truth registry of all 19 Senku.exe tools. |
| [`SECURITY.md`](SECURITY.md) | Defense-in-depth security architecture, supported versions & disclosure SLA. |
| [`CITATION.cff`](CITATION.cff) | Formal citation metadata (ORCID + Zenodo DOI). |
| [`.github/CODEOWNERS`](.github/CODEOWNERS) | Default maintainer ownership rules. |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Contribution workflow and zero-dependency engineering standards. |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Contributor Covenant v2.1 community standards. |
| [`SUPPORT.md`](SUPPORT.md) | Support channels and diagnostics guide. |
| [`GOVERNANCE.md`](GOVERNANCE.md) | Maintainer roles, decision-making, and SemVer release policy. |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) | Standardized YAML issue forms and private security contact links. |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | Default pull request review checklist. |
| [`.github/dependabot.yml`](.github/dependabot.yml) | Weekly automated GitHub Actions updates. |
| [`.github/workflows/reusable-python-ci.yml`](.github/workflows/reusable-python-ci.yml) | Reusable SHA-pinned Python 3.10–3.14 CI matrix & zero-dependency gate. |
| [`.github/workflows/reusable-security.yml`](.github/workflows/reusable-security.yml) | Reusable AST security scan, secret check, workflow audit & CycloneDX SBOM. |
| [`.github/workflows/reusable-release.yml`](.github/workflows/reusable-release.yml) | Reusable wheel/sdist build, SHA-256 manifest & optional GitHub Release. |
| [`.github/workflows/org-health.yml`](.github/workflows/org-health.yml) | Scheduled weekly catalog & repository health audit. |
| [`.github/workflows/validate.yml`](.github/workflows/validate.yml) | CI validation for Markdown, YAML, `CATALOG.json`, `SECURITY.md`, and least-privilege Actions. |

## Platform & Ecosystem

- **Web Portal:** [`senku-exe.github.io`](https://senku-exe.github.io/) — Interactive catalog, search, install snippets, and security architecture.
- **Unified Suite CLI:** [`Senku-exe/senku-kit`](https://github.com/Senku-exe/senku-kit) — Launcher, environment doctor, repo hygiene auditor & SBOM generator.
- **Supply-Chain Security:** [`Senku-exe/lock-audit`](https://github.com/Senku-exe/lock-audit) — Offline lockfile & Actions supply-chain auditor.
- **CI Policy Gate:** [`Senku-exe/policy-gate`](https://github.com/Senku-exe/policy-gate) — GitHub Actions, CODEOWNERS & compliance scorecard gate.

See [`CATALOG.json`](CATALOG.json) or [`profile/README.md`](profile/README.md) for the complete list of all 19 zero-dependency tools.
