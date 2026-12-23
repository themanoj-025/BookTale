# ADR 0001: Initial Architecture — BookTale

- **Status:** Accepted
- **Date:** 2026-12-22

## Context

Book recommendation platform powered by FastAPI & Redis.

## Decision

Use a modular Python codebase with automated CI/CD checks (linting, testing, security audits, and deterministic lockfile validation via `requirements.lock`).

## Consequences

- Clear separation between runtime dependencies, tests, and CI workflows.
- Future major architecture changes should be recorded as numbered ADRs in `docs/adr/`.
