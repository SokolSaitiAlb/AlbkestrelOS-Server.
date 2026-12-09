# Phase 0 — Technical Research Plan

**Objective:** resolve platform, security, architecture, reuse, and licensing questions before implementation.

## Research workstreams

### R0.1 — Home Droid architecture audit
Inspect the public repository and documentation:
- project structure and module boundaries;
- Android entry points and lifecycle;
- foreground service declarations and notification behavior;
- process launching and supervision;
- native binary packaging, ABI splits, extraction, and execution constraints;
- PRoot/Linux runtime approach;
- dashboard/API communication;
- authentication, network exposure, and secret handling;
- dependency provenance, licenses, update process, and notices.

Deliverable: `HOMEDROID_ARCHITECTURE_AUDIT.md` with evidence, strengths, limitations, and ideas to independently evaluate. Do not copy source code.

### R0.2 — Existing AlbkestrelOS repository audit
Candidate repositories:
- Albkestrel Launcher;
- AlbkestrelOS Automation;
- DevOps Engineering Lab;
- Virtualized Ubuntu/Minecraft infrastructure;
- AlbkestrelOS Intelligence;
- other repositories only when relevant and accessible.

For each candidate, inspect source tree, actual implementation, tests, CI, dependencies, license, and maintenance status.

Classify every candidate artifact:
- **REUSE:** compatible code that can be reused under its license and provenance requirements.
- **ADAPT:** concept or contract requiring a clean implementation or a reviewed adaptation.
- **REFERENCE ONLY:** useful documentation or operational pattern, but unsuitable for code reuse.
- **REJECT:** incompatible, unmaintained, insecure, or license-incompatible.

Deliverable: `EXISTING_REPOSITORIES_AUDIT.md`.

### R0.3 — Android platform compatibility
Research official Android documentation and test representative devices/API levels:
- foreground service types and permissions;
- background start restrictions;
- notification requirements;
- Doze, app standby, battery optimization, force-stop, reboot, memory pressure;
- local network access and permission changes;
- SAF, persistable URI grants, removable storage, USB OTG;
- supported metrics and thermal/battery visibility.

Deliverable: `ANDROID_COMPATIBILITY_MATRIX.md` with API level, requirement, behavior, test evidence, and limitation.

Do not promise a broad Android version range until the actual implementation and distribution requirements are known.

### R0.4 — Security and threat model
Identify assets, actors, trust boundaries, attack surfaces, abuse cases, and mitigations.

Minimum assets:
- administrator credentials and sessions;
- private files and document grants;
- service configuration and process arguments;
- logs and diagnostics;
- API client identities and scopes;
- signing and update integrity.

Minimum threats:
- unauthorized LAN client;
- stolen/replayed session;
- malicious browser origin;
- path traversal or document URI confusion;
- oversized upload / resource exhaustion;
- malicious or replaced service binary;
- log leakage;
- compromised ecosystem client;
- AI/Automation issuing unsafe actions;
- insecure remote access configuration.

Deliverables: threat model, permission matrix, authentication design, security test plan.

### R0.5 — Server/API technology evaluation
Compare embedded HTTP server candidates and dashboard approaches on:
- Android support and lifecycle;
- TLS and certificate support;
- WebSocket/SSE;
- request streaming and backpressure;
- memory footprint;
- maintenance and license;
- testing and observability.

Deliverable: ADR with selected option, alternatives, trade-offs, and proof-of-concept results.

### R0.6 — File and USB storage research
Evaluate SAF providers, persistable grants, removable storage, file naming, streaming, cancellation, checksums, filesystem differences, and safe failure on device removal.

Deliverable: storage ADR and physical-device test plan.

### R0.7 — Process supervisor feasibility
Define exactly what process types can be launched without root, how executable provenance is verified, how child process lifetime behaves, how logs are bounded, and how crash loops are stopped.

Deliverable: supervisor ADR and threat-model update. Do not equate this with Docker/container support.

### R0.8 — Ecosystem contracts
Define client identity, API versioning, scopes, event schemas, revocation, and failure isolation for Health, Automation, Launcher, and Intelligence.

Deliverable: API contract draft and integration test strategy.

### R0.9 — License and supply chain
For every direct/transitive dependency, native binary, dashboard package, and optional service:
- identify exact version and source;
- verify SPDX license and notices;
- identify copyleft/redistribution obligations;
- review security advisories and maintenance;
- record checksums/provenance;
- include in SBOM before release.

Deliverable: dependency inventory, third-party notices plan, and license approval record.

## Required Phase 0 output

- [ ] Home Droid audit.
- [ ] Existing repository reuse audit.
- [ ] Android compatibility matrix.
- [ ] Threat model and permission matrix.
- [ ] API and module boundary design.
- [ ] Technology comparison and ADRs.
- [ ] Storage/USB design.
- [ ] Process supervision feasibility decision.
- [ ] License and supply-chain policy.
- [ ] Test strategy and MVP acceptance criteria.
- [ ] Phase 0 exit review.

## Research quality rules

- Prefer official Android documentation for platform behavior.
- Cite exact repository paths, commit hashes, documentation URLs, and access date.
- Separate verified facts from interpretation and assumptions.
- Do not infer implementation from README claims alone.
- Do not mark behavior compatible without tests or strong documented evidence.
- Record unresolved questions instead of silently guessing.
