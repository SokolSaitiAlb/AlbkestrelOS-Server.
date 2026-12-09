# Agent Instructions — AlbkestrelOS Server

These instructions apply to OpenCode Go, coding agents, and human contributors using AI assistance.

## Project status and source of truth

- The repository is currently in **Phase 0 — Research & Architecture**.
- Read `README.md`, `ROADMAP.md`, `TODO.md`, and the relevant files under `docs/` before proposing implementation.
- Roadmap and accepted Architecture Decision Records (ADRs) are the source of truth.
- Do not claim a feature exists unless its implementation and tests are present.

## Required workflow

1. Inspect the repository, current branch, working tree, and relevant code before changing anything.
2. Summarize the task, assumptions, intended files, and acceptance criteria.
3. Keep changes bounded and logically grouped.
4. Prefer small, reviewable diffs over broad rewrites.
5. Add tests for changed behavior and update documentation when contracts change.
6. Run the narrowest relevant tests first, then the full required validation.
7. Report exact commands, results, failures, changed files, and unresolved risks.

## Architecture constraints

- Keep Android platform adapters separate from domain logic.
- Keep Server Core independent from optional service modules.
- Use versioned API contracts.
- Treat Health, Automation, Launcher, and Intelligence as clients of Server APIs, not as privileged internal dependencies.
- Avoid cyclic dependencies between ecosystem applications.
- Do not introduce PRoot, Docker-like claims, media servers, or remote access into the MVP without an approved roadmap/ADR change.
- Do not assume Android provides unrestricted daemon, filesystem, process, or network capabilities.

## Security constraints

- No root requirement or root-only implementation in the MVP.
- No arbitrary shell execution endpoint.
- No unrestricted command execution by AI or Automation.
- All administrative operations require authentication, authorization, validation, and audit events.
- Apply least privilege and fail closed.
- Never log credentials, tokens, private file contents, or sensitive identifiers.
- Do not weaken TLS, Android network security, or storage permissions to make tests pass.
- Do not expose the dashboard publicly by default.
- Do not add telemetry or cloud transmission without explicit product approval and documentation.

## Dependencies and licensing

Before adding a dependency or binary:
- Explain why it is needed and why platform APIs are insufficient.
- Verify current maintenance and Android/ABI compatibility.
- Identify the exact license and required notices.
- Check transitive dependencies and redistribution obligations.
- Record it in the dependency inventory/SBOM process.
- Do not copy code from Home Droid or other repositories unless the maintainer explicitly approves a license-compatible reuse plan.

## Repository and Git safety

Unless explicitly authorized for a specific task:
- Do not push branches.
- Do not merge pull requests.
- Do not publish releases.
- Do not change repository settings or branch protections.
- Do not add, reveal, or modify secrets, signing keys, or credentials.
- Do not force-push, rewrite history, or delete branches.
- Do not commit generated build outputs or local machine files.

Use a feature branch and provide a reviewable diff. If the working tree contains user changes, preserve them.

## OpenCode Go usage

OpenCode Go is an acceleration tool, not an authority. Use it for bounded implementation, test generation, code review, documentation, and repository analysis. Keep tasks small enough to review. Do not assume subscription cost, model capability, or agent confidence is evidence of correctness.

A good task prompt includes:
- Current phase and relevant ADR.
- Exact scope and non-goals.
- Files or modules allowed to change.
- Acceptance criteria.
- Required tests and validation commands.
- Explicit prohibited actions.
- Required final report format.

## Completion report format

Every task must end with:

1. **Status:** PASS / PARTIAL / BLOCKED / FAIL.
2. **Scope:** what was requested.
3. **Files changed:** exact paths.
4. **Implementation:** concise summary.
5. **Validation:** commands, results, exit codes.
6. **Security/licensing impact:** changes or none.
7. **Known limitations:** unresolved items.
8. **Git state:** branch, commit status, push/PR status.

If validation cannot be run, say so explicitly. Never fabricate test results.
