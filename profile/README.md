# Senku.exe — Scientific & Agentic Software Lab

**Deterministic, zero-dependency developer tooling and reproducible open-science research.**

Founded by **Subrat Sahu** ([@subratsahu3](https://github.com/subratsahu3) · [Portfolio](https://subratsahu3.github.io/) · [ORCID](https://orcid.org/0009-0003-4409-1389))

[![License: MIT](https://img.shields.io/badge/License-MIT-38bdf8?style=flat-square)](https://github.com/Senku-exe/.github/blob/main/LICENSE)
[![Zenodo DOI](https://img.shields.io/badge/Zenodo_DOI-10.5281%2Fzenodo.25093272-0284c7?style=flat-square&logo=zenodo&logoColor=white)](https://doi.org/10.5281/zenodo.25093272)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0003--4409--1389-A6CE39?style=flat-square&logo=orcid&logoColor=111111)](https://orcid.org/0009-0003-4409-1389)
[![Org CI](https://github.com/Senku-exe/.github/actions/workflows/validate.yml/badge.svg)](https://github.com/Senku-exe/.github/actions/workflows/validate.yml)
[![Zero Dependency](https://img.shields.io/badge/Dependencies-Zero-34d399?style=flat-square)](#engineering-charter)

---

## Flagship Open-Source Tools

Every CLI tool below ships as a **zero-dependency Python package** with a reusable **GitHub Action** (`action.yml`), deterministic machine-readable outputs, and automated CI verification.

| Repository | Version | CI | Purpose |
| :--- | :---: | :---: | :--- |
| [**`eval-ledger`**](https://github.com/Senku-exe/eval-ledger) | [![Release](https://img.shields.io/github/v/release/Senku-exe/eval-ledger?style=flat-square&color=38bdf8)](https://github.com/Senku-exe/eval-ledger/releases) | [![CI](https://github.com/Senku-exe/eval-ledger/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/eval-ledger/actions/workflows/ci.yml) | SHA-256 hash-chained benchmark & agent eval regression ledger with metric deltas, JUnit XML export, and PR summaries. |
| [**`env-doctor`**](https://github.com/Senku-exe/env-doctor) | [![Release](https://img.shields.io/github/v/release/Senku-exe/env-doctor?style=flat-square&color=38bdf8)](https://github.com/Senku-exe/env-doctor/releases) | [![CI](https://github.com/Senku-exe/env-doctor/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/env-doctor/actions/workflows/ci.yml) | `.env` parser, parity checker, key-only diffs, redacted template generator, and offline secret-pattern linter. |
| [**`spec-diff`**](https://github.com/Senku-exe/spec-diff) | [![Release](https://img.shields.io/github/v/release/Senku-exe/spec-diff?style=flat-square&color=38bdf8)](https://github.com/Senku-exe/spec-diff/releases) | [![CI](https://github.com/Senku-exe/spec-diff/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/spec-diff/actions/workflows/ci.yml) | Deterministic CSV/TSV scientific dataset diffing, schema verification, and numeric drift checks (`--atol`, `--rtol`, RMSE). |
| [**`log-prism`**](https://github.com/Senku-exe/log-prism) | [![Release](https://img.shields.io/github/v/release/Senku-exe/log-prism?style=flat-square&color=38bdf8)](https://github.com/Senku-exe/log-prism/releases) | [![CI](https://github.com/Senku-exe/log-prism/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/log-prism/actions/workflows/ci.yml) | JSONL/NDJSON structured log slicer, error-rate gating, and `p50`/`p95`/`p99` latency percentile analyzer. |

---

## Research & Interactive Workbenches

- **[Q-MED Lab](https://subratsahu3.github.io/qmed-quantum-lab/lab/)** ([repo](https://github.com/subratsahu3/qmed-quantum-lab)) — Exact `8×8` pseudomode open-quantum-system simulator (Python & browser RK4), CHSH Bell tomography, Floquet phase-space scanner, and thermodynamic audit.
- **[SpecLab-Spectrum-Analyzer](https://pypi.org/project/speclab-spectrum-analyzer/)** — PyPI spectroscopy toolkit featuring AsLS fluorescence baseline removal, Savitzky-Golay smoothing, and derivative spectral comparison.
- **[Frontier Science Preprint (2026)](https://subratsahu3.github.io/papers/)** — Nine verified zero-backend TypeScript simulation engines benchmarked within 60 Hz frame budgets.
- **Agentic Systems & Reliability:** [ISOMORPH](https://github.com/subratsahu3/isomorph) · [TraceForge AI](https://subratsahu3.github.io/traceforge-ai/) · [AgentOps](https://github.com/subratsahu3/agentops-platform) · [PayPal Order Engine](https://subratsahu3.github.io/paypal-order-engine/)

---

## Engineering Charter

1. **Zero-Dependency Core** — Standard-library-first tooling keeps CI fast, reproducible, auditable, and free from transitive supply-chain bloat.
2. **Deterministic Verification** — Every metric, diff, and lint result is repeatable across local development and CI runners.
3. **CI-Native Distribution** — Every package works both as a standalone CLI and as a drop-in GitHub Action.
4. **Transparent Research** — Open source code, pinned releases, clear changelogs, and reproducible benchmarks.

---

## Community, Governance & Security

| Resource | Link |
| :--- | :--- |
| Contributing Guide | [CONTRIBUTING.md](https://github.com/Senku-exe/.github/blob/main/CONTRIBUTING.md) |
| Code of Conduct | [CODE_OF_CONDUCT.md](https://github.com/Senku-exe/.github/blob/main/CODE_OF_CONDUCT.md) |
| Security Policy | [SECURITY.md](https://github.com/Senku-exe/.github/blob/main/SECURITY.md) |
| Support & Help | [SUPPORT.md](https://github.com/Senku-exe/.github/blob/main/SUPPORT.md) |
| Governance | [GOVERNANCE.md](https://github.com/Senku-exe/.github/blob/main/GOVERNANCE.md) |
| Discussions | [Org Discussions](https://github.com/Senku-exe/.github/discussions) |

---

<p align="center"><sub>Built with rigor at <strong>Senku.exe</strong> · Licensed under the <a href="https://github.com/Senku-exe/.github/blob/main/LICENSE">MIT License</a></sub></p>
