# Contributing to Senku.exe

Thank you for contributing to **Senku.exe**! All repositories in this organization share the same engineering bar: **deterministic behavior, zero runtime dependencies in core packages, crisp tests, and clean documentation.**

## Ways to Contribute

- **Bug reports** — Use the structured Bug Report form with minimal reproduction steps.
- **Feature requests** — Explain the real-world workflow, expected CLI/API interface, and CI impact.
- **Code & tests** — Open a pull request against `main` with passing automated checks.
- **Documentation & benchmarks** — Improve examples, guides, and reproducible verification suites.

## Engineering Standards

1. **Zero-dependency core:** Prefer the Python standard library for core runtime packages so tools stay fast, auditable, and supply-chain lean.
2. **Deterministic outputs:** Ensure identical inputs yield identical outputs (sorted keys, stable formatting, explicit tolerances).
3. **Clear exit codes:** CLIs should document and preserve consistent non-zero exit codes for CI gating.
4. **Tests required:** Every bug fix or feature must include automated tests covering happy paths and edge cases.
5. **No secrets:** Never commit API keys, tokens, `.env` values, or private credentials.

## Pull Request Workflow

1. Fork the target repository and create a focused branch (`feat/<name>`, `fix/<name>`, or `docs/<name>`).
2. Keep commits concise and descriptive (Conventional Commits recommended: `feat:`, `fix:`, `docs:`, `test:`, `chore:`).
3. Run the repository's local test suite (e.g., `python -m unittest discover -s tests`) before opening a PR.
4. Ensure CI passes and fill out the PR checklist.

## Code of Conduct

By participating in this project, you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md).

## Questions?

See [SUPPORT.md](SUPPORT.md) or start a thread in [GitHub Discussions](https://github.com/Senku-exe/.github/discussions).
