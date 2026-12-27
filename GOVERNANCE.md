# Governance

**Senku.exe** is an independent open-source scientific & agentic software engineering organization founded and maintained by **Subrat Sahu** (`@subratsahu3`).

## Roles

- **Lead Maintainer (`@subratsahu3`):** Responsible for roadmap direction, security response, PR reviews, release tagging, and Code of Conduct enforcement.
- **Contributors:** Anyone who submits pull requests, bug reports, benchmarks, documentation improvements, or discussion answers.

## Decision Making

- Routine bug fixes, tests, and documentation improvements are reviewed directly on pull requests.
- Significant API/CLI breaking changes require a brief proposal in GitHub Issues or Discussions before implementation.

## Versioning & Releases

All repositories follow **Semantic Versioning (SemVer)**:

- `PATCH` (`0.x.y`) — Backward-compatible bug fixes and documentation updates.
- `MINOR` (`0.x.0`) — Backward-compatible features, flags, and formatters.
- `MAJOR` (`x.0.0`) — Breaking CLI/API or schema changes.

Every release corresponds to a verified `main` commit with passing CI and updated `CHANGELOG.md` entries.
