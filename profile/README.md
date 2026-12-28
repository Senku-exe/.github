# Senku.exe — Scientific & Agentic Software Lab

**19 deterministic, zero-dependency developer tools, supply-chain security gates, and reproducible open-science research.**

Founded by **Subrat Sahu** ([@subratsahu3](https://github.com/subratsahu3) · [Portal](https://senku-exe.github.io/) · [Portfolio](https://subratsahu3.github.io/) · [ORCID](https://orcid.org/0009-0003-4409-1389))

[![Portal](https://img.shields.io/badge/Portal-senku--exe.github.io-0284c7?style=flat-square)](https://senku-exe.github.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-38bdf8?style=flat-square)](https://github.com/Senku-exe/.github/blob/main/LICENSE)
[![Org CI](https://github.com/Senku-exe/.github/actions/workflows/validate.yml/badge.svg)](https://github.com/Senku-exe/.github/actions/workflows/validate.yml)
[![Zero Dependency](https://img.shields.io/badge/Core_Deps-Zero-34d399?style=flat-square)](#engineering-charter)
[![Tools](https://img.shields.io/badge/Open_Source_Tools-19-a78bfa?style=flat-square)](#tool-ecosystem)

```bash
# Install the unified suite launcher, environment doctor, and security auditor
pip install git+https://github.com/Senku-exe/senku-kit.git
senku-kit list
senku-kit doctor
```

---

## Tool Ecosystem

Every repository ships as a **zero-dependency Python package** (`dependencies = []`) with deterministic machine-readable outputs, unit tests, Dependabot updates, SHA-pinned CI & security workflows, and automated GitHub Actions verification.

### Platform, Supply-Chain & CI Security
| Repository | CI | Action | What it does |
| :--- | :---: | :---: | :--- |
| [**`senku-kit`**](https://github.com/Senku-exe/senku-kit) (`v0.1.0`) | [![CI](https://github.com/Senku-exe/senku-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/senku-kit/actions/workflows/ci.yml) | Yes | Unified suite launcher, environment doctor, repo hygiene auditor, and CycloneDX 1.5 SBOM generator. |
| [**`lock-audit`**](https://github.com/Senku-exe/lock-audit) (`v0.1.0`) | [![CI](https://github.com/Senku-exe/lock-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/lock-audit/actions/workflows/ci.yml) | Yes | Offline supply-chain & lockfile auditor (unpinned deps, hashes, typosquats, diffs, SARIF 2.1.0). |
| [**`policy-gate`**](https://github.com/Senku-exe/policy-gate) (`v0.1.0`) | [![CI](https://github.com/Senku-exe/policy-gate/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/policy-gate/actions/workflows/ci.yml) | Yes | Deterministic CI governance gate: Actions least-privilege, script injection, CODEOWNERS & 0–100 scorecard. |

### Quantum & Scientific Computing
| Repository | CI | Action | What it does |
| :--- | :---: | :---: | :--- |
| [**`quantum-lint`**](https://github.com/Senku-exe/quantum-lint) (`v0.1.0`) | [![CI](https://github.com/Senku-exe/quantum-lint/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/quantum-lint/actions/workflows/ci.yml) | — | OpenQASM 2.0 circuit linter, entanglement entropy (`S(q₀)`), and exact statevector equivalence checker. |
| [**`tensor-forge`**](https://github.com/Senku-exe/tensor-forge) (`v0.1.0`) | [![CI](https://github.com/Senku-exe/tensor-forge/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/tensor-forge/actions/workflows/ci.yml) | — | Symbolic 7D SI dimensional analysis `[M, L, T, I, Θ, N, J]`, homogeneity checker, and unit converter. |
| [**`spec-diff`**](https://github.com/Senku-exe/spec-diff) (`v0.5.0`) | [![CI](https://github.com/Senku-exe/spec-diff/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/spec-diff/actions/workflows/ci.yml) | Yes | Deterministic CSV/TSV scientific dataset diffing, schema verification, and numeric drift checks (`--atol`/`--rtol`, RMSE). |
| [**`bayesian-watch`**](https://github.com/Senku-exe/bayesian-watch) (`v0.1.0`) | [![CI](https://github.com/Senku-exe/bayesian-watch/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/bayesian-watch/actions/workflows/ci.yml) | — | Online Welford stats, EWMA/CUSUM drift alarms, and exact Beta-Binomial conjugate Bayesian updater. |

### AI Safety, Reliability & Auditability
| Repository | CI | Action | What it does |
| :--- | :---: | :---: | :--- |
| [**`prompt-firewall`**](https://github.com/Senku-exe/prompt-firewall) (`v0.1.0`) | [![CI](https://github.com/Senku-exe/prompt-firewall/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/prompt-firewall/actions/workflows/ci.yml) | — | Offline prompt-injection, Unicode smuggling, and Base64 jailbreak analyzer with SARIF output & sanitizer. |
| [**`eval-ledger`**](https://github.com/Senku-exe/eval-ledger) (`v0.7.0`) | [![CI](https://github.com/Senku-exe/eval-ledger/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/eval-ledger/actions/workflows/ci.yml) | Yes | SHA-256 hash-chained benchmark & agent eval regression ledger with JUnit XML export and PR summaries. |
| [**`mem-witness`**](https://github.com/Senku-exe/mem-witness) (`v0.1.0`) | [![CI](https://github.com/Senku-exe/mem-witness/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/mem-witness/actions/workflows/ci.yml) | — | Domain-separated SHA-256 Merkle tree, `O(log N)` inclusion proofs, and tamper-evident audit verifier. |
| [**`secret-sentry`**](https://github.com/Senku-exe/secret-sentry) (`v0.1.0`) | [![CI](https://github.com/Senku-exe/secret-sentry/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/secret-sentry/actions/workflows/ci.yml) | — | Shannon-entropy & signature-based secret scanner with redaction and inline allowlists. |

### CI, Observability & Developer Quality Gates
| Repository | CI | Action | What it does |
| :--- | :---: | :---: | :--- |
| [**`env-doctor`**](https://github.com/Senku-exe/env-doctor) (`v0.5.0`) | [![CI](https://github.com/Senku-exe/env-doctor/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/env-doctor/actions/workflows/ci.yml) | Yes | `.env` parser, parity checker, key-only diffs, redacted templates, and offline secret-pattern linter. |
| [**`log-prism`**](https://github.com/Senku-exe/log-prism) (`v0.5.0`) | [![CI](https://github.com/Senku-exe/log-prism/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/log-prism/actions/workflows/ci.yml) | Yes | JSONL/NDJSON structured log slicer, error-rate gating, and `p50`/`p95`/`p99` latency percentiles. |
| [**`chrono-guard`**](https://github.com/Senku-exe/chrono-guard) (`v0.1.0`) | [![CI](https://github.com/Senku-exe/chrono-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/chrono-guard/actions/workflows/ci.yml) | — | Flaky-test root-cause classifier with exact 95% Wilson score intervals and runtime z-score drift. |
| [**`ast-xray`**](https://github.com/Senku-exe/ast-xray) (`v0.1.0`) | [![CI](https://github.com/Senku-exe/ast-xray/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/ast-xray/actions/workflows/ci.yml) | — | Pure-stdlib Python AST complexity, nesting depth, mutable default detector, and Tarjan import cycles. |

### Algorithms, APIs & Systems Simulation
| Repository | CI | Action | What it does |
| :--- | :---: | :---: | :--- |
| [**`dag-smith`**](https://github.com/Senku-exe/dag-smith) (`v0.1.0`) | [![CI](https://github.com/Senku-exe/dag-smith/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/dag-smith/actions/workflows/ci.yml) | — | Task DAG planner with Kahn cycle detection, Critical Path Method (CPM), wave schedule & Mermaid export. |
| [**`schema-oracle`**](https://github.com/Senku-exe/schema-oracle) (`v0.1.0`) | [![CI](https://github.com/Senku-exe/schema-oracle/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/schema-oracle/actions/workflows/ci.yml) | — | JSON Schema inferrer, breaking-change diff classifier, and boundary payload generator. |
| [**`graph-pulse`**](https://github.com/Senku-exe/graph-pulse) (`v0.1.0`) | [![CI](https://github.com/Senku-exe/graph-pulse/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/graph-pulse/actions/workflows/ci.yml) | — | Directed weighted graph engine: exact Dijkstra shortest path and converged PageRank power iteration. |
| [**`rate-sim`**](https://github.com/Senku-exe/rate-sim) (`v0.1.0`) | [![CI](https://github.com/Senku-exe/rate-sim/actions/workflows/ci.yml/badge.svg)](https://github.com/Senku-exe/rate-sim/actions/workflows/ci.yml) | — | Discrete-event rate-limiter simulator comparing Token Bucket, Leaky Bucket, and Sliding Window. |

---

## Defense-in-Depth Security & Reusable CI

All repositories inherit our hardened baseline from [`Senku-exe/.github`](https://github.com/Senku-exe/.github):

- **GitHub Security:** Secret scanning, push protection, Dependabot alerts & automated security updates, and Private Vulnerability Reporting enabled across every repository.
- **Branch Integrity:** Active `protect-main` rulesets block accidental deletion and non-fast-forward force-pushes.
- **SHA-Pinned Reusable Workflows:** Adopt [`reusable-python-ci.yml`](https://github.com/Senku-exe/.github/blob/main/.github/workflows/reusable-python-ci.yml), [`reusable-security.yml`](https://github.com/Senku-exe/.github/blob/main/.github/workflows/reusable-security.yml), and [`reusable-release.yml`](https://github.com/Senku-exe/.github/blob/main/.github/workflows/reusable-release.yml) with least-privilege `permissions:` and CycloneDX SBOM + `SHA256SUMS.txt` provenance artifacts.

---

## Research & Interactive Workbenches

- **[Senku.exe Tool Portal](https://senku-exe.github.io/)** — Searchable catalog, install commands, security architecture, and workflow templates.
- **[Q-MED Lab](https://subratsahu3.github.io/qmed-quantum-lab/lab/)** ([repo](https://github.com/subratsahu3/qmed-quantum-lab)) — Exact `8×8` pseudomode open-quantum-system simulator (Python & browser RK4), CHSH Bell tomography, Floquet phase-space scanner, and thermodynamic audit.
- **[SpecLab-Spectrum-Analyzer](https://pypi.org/project/speclab-spectrum-analyzer/)** — PyPI spectroscopy toolkit featuring AsLS fluorescence baseline removal, Savitzky-Golay smoothing, and derivative spectral comparison.
- **[Frontier Science Preprint (2026)](https://subratsahu3.github.io/papers/)** — Nine verified zero-backend TypeScript simulation engines benchmarked within 60 Hz frame budgets.
- **Agentic Systems & Reliability:** [ISOMORPH](https://github.com/subratsahu3/isomorph) · [TraceForge AI](https://subratsahu3.github.io/traceforge-ai/) · [AgentOps](https://github.com/subratsahu3/agentops-platform) · [PayPal Order Engine](https://subratsahu3.github.io/paypal-order-engine/)

---

## Engineering Charter

1. **Zero-Dependency Core** — Standard-library-first tooling keeps CI fast, reproducible, auditable, and free from transitive supply-chain bloat.
2. **Deterministic Verification** — Every metric, diff, proof, and lint result is repeatable across local development and CI runners.
3. **Defense-in-Depth by Default** — Least-privilege workflows, SHA-pinned Actions, secret scanning, private disclosure, and verifiable SBOM/SHA-256 artifacts across all repos.

---

## Community, Governance & Security

[Portal](https://senku-exe.github.io/) · [Catalog](https://github.com/Senku-exe/.github/blob/main/CATALOG.json) · [Contributing](https://github.com/Senku-exe/.github/blob/main/CONTRIBUTING.md) · [Code of Conduct](https://github.com/Senku-exe/.github/blob/main/CODE_OF_CONDUCT.md) · [Security Policy](https://github.com/Senku-exe/.github/blob/main/SECURITY.md) · [Support](https://github.com/Senku-exe/.github/blob/main/SUPPORT.md) · [Governance](https://github.com/Senku-exe/.github/blob/main/GOVERNANCE.md) · [Cite](https://github.com/Senku-exe/.github/blob/main/CITATION.cff) · [Discussions](https://github.com/Senku-exe/.github/discussions)
