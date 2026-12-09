# AlbkestrelOS Server — Roadmap

**Current status:** Phase 0 — Research & Architecture  
**Release strategy:** gated, incremental delivery  
**Principle:** no phase is complete until its exit criteria are evidenced.

This roadmap is a plan, not a claim that listed capabilities already exist. Dates are intentionally omitted until Phase 0 establishes scope, platform constraints, and available development capacity.

## Phase 0 — Research & Architecture

**Goal:** establish a technically defensible, secure, legally clean foundation before implementation.

- [ ] Audit Home Droid architecture, lifecycle, process handling, native binaries, dashboard, and security boundaries.
- [ ] Audit candidate AlbkestrelOS repositories for reusable code, contracts, patterns, tests, and licenses.
- [ ] Build Android API compatibility matrix for the intended minimum and target SDK.
- [ ] Research foreground service types, notification requirements, background restrictions, Doze, reboot and force-stop behavior.
- [ ] Validate LAN networking and local network permission requirements across Android versions.
- [ ] Define SAF and USB OTG storage access behavior and limitations.
- [ ] Produce threat model, data classification, permission matrix, and security test plan.
- [ ] Evaluate embedded HTTP server and dashboard technology options.
- [ ] Define process supervision boundaries and resource limits.
- [ ] Define API versioning and ecosystem integration contracts.
- [ ] Create ADRs for major technology and security decisions.
- [ ] Produce third-party dependency and license policy.
- [ ] Define test strategy, supported-device policy, and MVP acceptance criteria.

**Exit criteria**
- [ ] All required research documents are reviewed.
- [ ] High-risk unknowns have mitigation or explicit deferral.
- [ ] No unapproved dependency or copied third-party code is planned.
- [ ] Architecture and MVP scope are approved by the maintainer.
- [ ] A buildable implementation plan exists.

## Phase 1 — Android Server Foundation

**Goal:** create a stable Android application foundation and explicit server lifecycle.

- [ ] Create Android project structure and build conventions.
- [ ] Implement server state model: STOPPED, STARTING, RUNNING, DEGRADED, STOPPING, FAILED.
- [ ] Implement user-initiated server start/stop flow.
- [ ] Implement Android-compliant foreground execution and persistent notification where required.
- [ ] Add configuration and persistence.
- [ ] Add structured logging and diagnostic identifiers.
- [ ] Add dependency injection only if justified by project scale.
- [ ] Add unit tests for state transitions and lifecycle orchestration.

**Exit criteria**
- [ ] App builds reproducibly.
- [ ] Start/stop state transitions are deterministic.
- [ ] Service lifecycle behavior is tested on physical hardware.
- [ ] No hidden background persistence or misleading uptime guarantee exists.

## Phase 2 — Security & LAN API

**Goal:** expose a secure, local, versioned control plane.

- [ ] Define first-run pairing and administrator enrollment.
- [ ] Implement secure credential/session storage.
- [ ] Implement authentication, authorization, session expiry, and revocation.
- [ ] Define scoped permissions and role boundaries.
- [ ] Implement API versioning and request validation.
- [ ] Implement REST endpoints for read-only status first.
- [ ] Add WebSocket/event channel with authenticated subscriptions.
- [ ] Evaluate TLS certificate lifecycle and trusted-client onboarding.
- [ ] Add rate limits, origin policy, CSRF protections where applicable, and audit events.
- [ ] Add negative tests for unauthenticated and unauthorized requests.

**Exit criteria**
- [ ] All administrative routes reject unauthenticated requests.
- [ ] Each operation enforces a documented scope.
- [ ] Secrets are not logged or stored in plaintext.
- [ ] LAN exposure is opt-in and documented.
- [ ] Security tests pass.

## Phase 3 — Web Dashboard

**Goal:** deliver a useful browser interface without weakening the API security model.

- [ ] Create responsive dashboard shell.
- [ ] Add authenticated pairing/login flow.
- [ ] Add server state and device overview.
- [ ] Add live status updates.
- [ ] Add service registry and authorized service controls.
- [ ] Add logs and event viewer with redaction.
- [ ] Add accessible loading, error, empty, and offline states.
- [ ] Add browser security headers and restrictive content policy.
- [ ] Add UI tests for critical flows.

**Exit criteria**
- [ ] Dashboard works on mobile and desktop browsers.
- [ ] UI never bypasses API authorization.
- [ ] Session expiry and server disconnect are handled safely.
- [ ] No sensitive information is exposed in browser storage or logs.

## Phase 4 — Monitoring, File Server & USB OTG

**Goal:** implement the initial product capabilities.

- [ ] Implement supported CPU and memory metrics with clear measurement semantics.
- [ ] Implement storage capacity and app-accessible storage metrics.
- [ ] Implement battery level, charging state, and temperature only where the platform exposes them.
- [ ] Implement file listing through user-granted SAF access.
- [ ] Implement bounded streaming upload and download.
- [ ] Implement safe path and content-name validation.
- [ ] Implement transfer history and cancellation.
- [ ] Implement checksum verification for completed transfers.
- [ ] Add USB OTG discovery/access flows where supported by device, provider, and filesystem.
- [ ] Handle revoked permissions, removed drives, low storage, and interrupted transfers.

**Exit criteria**
- [ ] Metrics are real, labelled, and tested; unsupported values are omitted or marked unavailable.
- [ ] File operations remain within user-authorized document trees.
- [ ] Large transfers are streamed without loading entire files into memory.
- [ ] Interrupted transfers do not corrupt existing files silently.
- [ ] USB removal and permission revocation fail safely.

## Phase 5 — Reliability & Service Management

**Goal:** safely manage only processes the application is permitted to own.

- [ ] Define service manifest and executable provenance requirements.
- [ ] Implement bounded process start/stop operations.
- [ ] Capture stdout/stderr with redaction and size limits.
- [ ] Implement health checks and explicit process states.
- [ ] Implement configurable restart policy with backoff and crash-loop protection.
- [ ] Implement resource/time limits where Android permits.
- [ ] Add diagnostic bundle export with user review and secret redaction.
- [ ] Add backup/restore for application configuration and metadata.
- [ ] Test low-memory, process death, reboot, network loss, and storage removal.

**Exit criteria**
- [ ] Supervisor cannot launch arbitrary user-supplied shell commands through public APIs.
- [ ] Restart loops are bounded.
- [ ] Process state is reconciled after application/process restart.
- [ ] Diagnostics do not disclose secrets.

## Phase 6 — AlbkestrelOS Ecosystem Integration

**Goal:** make Server a well-defined infrastructure provider for companion applications.

- [ ] Publish versioned API schemas and Kotlin client contracts.
- [ ] Implement read-only Health integration for metrics and service health.
- [ ] Implement Automation event subscriptions and approved action contracts.
- [ ] Implement Launcher status and quick-action contracts.
- [ ] Implement Intelligence read-only diagnostic context with redaction.
- [ ] Route all write actions through policy and explicit authorization.
- [ ] Add integration tests and compatibility/version negotiation.
- [ ] Document scopes and revoke access per client.

**Exit criteria**
- [ ] Each client has a separate identity and minimum required scopes.
- [ ] Client revocation takes effect immediately.
- [ ] AI cannot directly execute shell commands or bypass the policy broker.
- [ ] Integration failures do not take down Server Core.

## Phase 7 — Optional Advanced Modules

**Goal:** add optional capabilities only after the core is stable.

Candidate modules:
- [ ] Linux userspace runtime (evaluate PRoot and alternatives).
- [ ] Alpine or another minimal userspace distribution.
- [ ] Media server integration.
- [ ] Audiobook/media services.
- [ ] Home automation integrations.
- [ ] Secure remote access / overlay network integration.
- [ ] Local AI inference and log analysis.
- [ ] Optional backup and synchronization modules.

**Exit criteria**
- [ ] Each module is isolated from core responsibilities.
- [ ] Each module has a verified license, provenance, update strategy, and resource budget.
- [ ] Modules can be disabled and removed without breaking the core.
- [ ] Remote access is opt-in and securely configured.

## Release gates

A release candidate must satisfy all applicable gates:

1. Build and static analysis pass.
2. Unit, integration, and device tests pass.
3. Security review has no unresolved critical/high findings.
4. Third-party notices and SBOM are current.
5. Data collection and network behavior are documented.
6. Upgrade, rollback, and backup behavior are tested.
7. Supported Android versions and known limitations are explicit.
8. Release signing uses protected keys and never falls back silently to debug signing.

## Change control

- Scope changes require a roadmap update.
- Architecture changes require an ADR.
- Security boundary changes require threat-model review.
- Dependency additions require license and maintenance review.
- No production release is implied by completion of a local build.
