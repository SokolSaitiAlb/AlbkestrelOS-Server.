# AlbkestrelOS Server — Master TODO

This checklist tracks work across the project. Items are unchecked until implementation evidence exists. Do not mark a task complete based only on generated code or an agent's claim.

## Project governance

- [ ] Confirm repository visibility and maintainer permissions.
- [ ] Add repository description and topics.
- [ ] Protect the default branch and require review for implementation PRs.
- [ ] Add CI for documentation checks, Android build, tests, and static analysis when code exists.
- [ ] Add issue templates and pull request template.
- [ ] Establish release and versioning policy.
- [ ] Add dependency update and vulnerability scanning policy.

## Phase 0 — Research

- [ ] Home Droid repository structure audit.
- [ ] Home Droid native binary and ABI audit.
- [ ] Home Droid process lifecycle and Android service audit.
- [ ] Home Droid authentication and network security audit.
- [ ] Home Droid license and third-party notices audit.
- [ ] Albkestrel Launcher source/dependency/license audit.
- [ ] Albkestrel Automation source/dependency/license audit.
- [ ] DevOps Engineering Lab source/dependency/license audit.
- [ ] Virtualized Ubuntu/Minecraft infrastructure documentation audit.
- [ ] AlbkestrelOS Intelligence API/security design audit.
- [ ] Record REUSE / ADAPT / REFERENCE ONLY decisions for each candidate component.
- [ ] Android 8–17 compatibility research (revise range based on chosen minSdk).
- [ ] Foreground service and background execution research.
- [ ] LAN permissions, TLS, and local network security research.
- [ ] SAF and USB OTG capability research.
- [ ] Define threat model and trust boundaries.
- [ ] Define data classification and retention policy.
- [ ] Define API scopes and client identity model.
- [ ] Compare Ktor Server with alternative embedded servers.
- [ ] Select dashboard framework.
- [ ] Define metrics semantics and unavailable-value behavior.
- [ ] Define process supervision constraints.
- [ ] Complete ADRs and Phase 0 exit review.

## Phase 1 — Android foundation

- [ ] Create Android Gradle project.
- [ ] Configure Kotlin, Android Gradle Plugin, SDK levels, and version catalog.
- [ ] Add baseline CI.
- [ ] Define module boundaries.
- [ ] Implement server lifecycle state machine.
- [ ] Implement user-initiated start/stop.
- [ ] Implement compliant foreground service and notification.
- [ ] Implement configuration persistence.
- [ ] Implement structured logs.
- [ ] Add unit tests and device smoke tests.

## Phase 2 — Security and API

- [ ] First-run pairing.
- [ ] Administrator enrollment.
- [ ] Session creation, expiry, and revocation.
- [ ] Android Keystore integration.
- [ ] Scoped authorization.
- [ ] API versioning and schema validation.
- [ ] Read-only status endpoints.
- [ ] Authenticated WebSocket events.
- [ ] TLS strategy and certificate lifecycle.
- [ ] Rate limiting and request size limits.
- [ ] Origin/CSRF/browser protections as applicable.
- [ ] Security negative tests and audit logging.

## Phase 3 — Dashboard

- [ ] Responsive dashboard shell.
- [ ] Pairing/login.
- [ ] Server status view.
- [ ] Device metrics view.
- [ ] Service registry view.
- [ ] Logs/events view.
- [ ] Connection lost and session expired states.
- [ ] Accessibility and keyboard navigation.
- [ ] Dashboard tests.

## Phase 4 — Monitoring and files

- [ ] CPU metrics.
- [ ] Memory metrics.
- [ ] Storage metrics.
- [ ] Battery state and temperature where exposed.
- [ ] SAF directory selection and persisted permissions.
- [ ] File listing.
- [ ] Streaming downloads.
- [ ] Streaming uploads.
- [ ] Transfer progress and cancellation.
- [ ] Checksum verification.
- [ ] USB OTG storage tests.
- [ ] Permission revoked / device removed / low storage tests.

## Phase 5 — Supervisor and reliability

- [ ] Service manifest format.
- [ ] Process ownership and provenance rules.
- [ ] Bounded process launcher.
- [ ] Stop and graceful shutdown.
- [ ] stdout/stderr capture and redaction.
- [ ] Health checks.
- [ ] Restart backoff.
- [ ] Crash-loop protection.
- [ ] Process state reconciliation.
- [ ] Diagnostics export.
- [ ] Configuration backup/restore.
- [ ] Reliability test matrix.

## Phase 6 — Ecosystem

- [ ] Publish API schema.
- [ ] Kotlin client SDK/contracts.
- [ ] Health read-only metrics adapter.
- [ ] Automation event/action adapter.
- [ ] Launcher status/quick-action adapter.
- [ ] Intelligence redacted diagnostic adapter.
- [ ] Per-client scopes and revocation.
- [ ] Integration tests.
- [ ] Compatibility policy.

## Phase 7 — Optional modules

- [ ] Linux userspace feasibility spike.
- [ ] PRoot/native binary security and license review.
- [ ] Optional media server feasibility.
- [ ] Optional remote access threat model.
- [ ] Optional local AI inference resource budget.
- [ ] Module install/update/uninstall lifecycle.
- [ ] Per-module SBOM and notices.

## Release readiness

- [ ] Build reproducible from documented instructions.
- [ ] All required CI checks pass.
- [ ] Supported Android versions verified on physical devices.
- [ ] Security review complete.
- [ ] No critical/high unresolved vulnerabilities.
- [ ] Privacy and network behavior documented.
- [ ] SBOM and third-party notices generated.
- [ ] Release signing verified; no debug-signing fallback.
- [ ] Backup/restore and upgrade path verified.
- [ ] Known limitations and release notes published.

## Agent execution checklist (OpenCode Go and other coding agents)

For every task:

- [ ] Read `AGENTS.md` and relevant design documents.
- [ ] Confirm current branch and clean/dirty working tree.
- [ ] State the intended scope and files before editing.
- [ ] Do not alter unrelated files.
- [ ] Do not add dependencies without explaining license, maintenance, and necessity.
- [ ] Add or update tests for behavior changes.
- [ ] Run the relevant build, tests, lint, and static checks.
- [ ] Report exact commands and exit codes.
- [ ] Report changed files and key decisions.
- [ ] List remaining risks and unverified assumptions.
- [ ] Do not commit, push, merge, release, or modify repository settings unless explicitly authorized.
