# Contributing to AlbkestrelOS Server

Thank you for contributing. The project prioritizes security, platform correctness, maintainability, and reviewable progress over feature count.

## Current contribution phase

The project is in Phase 0 — Research & Architecture. Implementation PRs should not establish major architecture by accident. First document the decision and obtain maintainer approval.

## Before starting

1. Read the README, roadmap, TODO, AGENTS, and relevant architecture/security documents.
2. Check open issues and pull requests to avoid duplicate work.
3. Confirm the target phase and acceptance criteria.
4. For architectural changes, propose an ADR before implementation.
5. For dependencies, include license and maintenance research.

## Branch and pull request workflow

- Use a descriptive branch, e.g. `docs/phase-0-research` or `feat/server-lifecycle`.
- Keep one logical change per PR.
- Do not push directly to the default branch for implementation work.
- Do not merge without explicit maintainer approval.
- Include tests, documentation, and migration notes where applicable.
- State what was not tested.

## Commit message convention

Use concise conventional-style messages:

- `docs: ...`
- `feat: ...`
- `fix: ...`
- `test: ...`
- `build: ...`
- `security: ...`
- `refactor: ...`

## Architecture Decision Records

Create an ADR for decisions that affect:
- module boundaries;
- Android lifecycle or foreground service strategy;
- API/server framework;
- authentication, authorization, or cryptography;
- storage and USB access;
- process supervision;
- ecosystem integration;
- third-party binaries or major dependencies.

Each ADR should include context, options considered, decision, consequences, security impact, and status.

## Testing expectations

- Unit tests for domain logic and state transitions.
- Integration tests for API, persistence, and process adapters.
- Instrumented tests for Android platform behavior.
- Security tests for authentication, authorization, input validation, path handling, and session lifecycle.
- Device tests for lifecycle, Doze, network changes, storage permissions, and USB OTG where hardware is required.

A passing compilation is not equivalent to passing tests or validating real Android behavior.

## Documentation

Update the relevant docs when changing:
- public API contracts;
- permissions or security boundaries;
- supported Android versions;
- configuration or data formats;
- dependency inventory or licenses;
- roadmap scope or acceptance criteria.

## Pull request checklist

- [ ] Scope matches the issue/approved task.
- [ ] No unrelated changes.
- [ ] Tests added or updated.
- [ ] Relevant validation executed and results reported.
- [ ] Security and privacy impact documented.
- [ ] Dependency/license impact documented.
- [ ] User-facing and developer docs updated.
- [ ] No secrets, signing keys, personal data, or generated artifacts included.
- [ ] Known limitations listed.
