# AlbkestrelOS Server

**An Android-based personal infrastructure node for the AlbkestrelOS ecosystem.**

AlbkestrelOS Server is a planned, independently implemented Android application that turns a supported Android device into a user-controlled local server. It will provide a secure LAN dashboard, device monitoring, file serving, managed application processes, and versioned integration APIs for other AlbkestrelOS applications.

> **Project status: Phase 0 — Research & Architecture.**
> This repository currently defines the product direction and engineering controls. It does not yet contain a production server runtime, dashboard, file server, process supervisor, or ecosystem integration.

## Project direction

- **Implementation strategy:** independent implementation, informed by architectural research of Home Droid and other established projects.
- **Product objective:** ecosystem platform, delivered incrementally.
- **Initial release:** Android Server Core, Web Dashboard, authentication/security, monitoring, file server, USB OTG access, process supervision, LAN access, logs, and service management.
- **Development approach:** research first, small reviewable changes, tests and evidence for every implementation phase.

We may reuse ideas, standards, and independently licensed components after review. We will not copy Home Droid source code or assets. Every third-party component must pass compatibility, maintenance, security, and license review before adoption.

## Product goals

1. Run a user-started server session through Android-supported lifecycle APIs.
2. Expose an authenticated dashboard and versioned API over the local network.
3. Report real device metrics without inventing unsupported measurements.
4. Serve files through Android's supported storage access mechanisms.
5. Support user-authorized USB OTG storage where the device and filesystem permit it.
6. Manage only processes and services that the application is authorized to start and control.
7. Provide structured logs, health state, and auditable administrative actions.
8. Offer scoped integration contracts for AlbkestrelOS Health, Automation, Launcher, and Intelligence.
9. Keep local operation possible without mandatory cloud accounts or data transmission.
10. Make advanced Linux runtimes, media services, remote access, and AI optional future modules—not MVP dependencies.

## Non-goals for the MVP

- No root requirement.
- No claim that Android is equivalent to a general-purpose Linux server.
- No Docker compatibility claim.
- No unrestricted shell or arbitrary command execution API.
- No public internet exposure by default.
- No guarantee of 24/7 uptime or immunity from Android process management.
- No automatic upload of logs, files, metrics, or personal data to cloud services.
- No bundled PRoot/Alpine/Jellyfin/Immich stack in the first release.

## Initial architecture

```text
AlbkestrelOS applications
  Health | Automation | Launcher | Intelligence
                 |
        Versioned, scoped API
                 |
       AlbkestrelOS Server
  +--------------------------------+
  | Authentication & Policy        |
  | API Gateway / WebSocket        |
  | Process & Service Supervisor   |
  | Metrics / Events / Logs        |
  | File & USB Storage Adapters    |
  | Configuration / Persistence   |
  +--------------------------------+
          |                 |
   Android platform     Local runtime
   lifecycle, SAF,       managed processes,
   USB, battery,         embedded HTTP server
   storage, network
          |
     Web Dashboard
```

See [Architecture](docs/ARCHITECTURE.md), [Research Plan](docs/RESEARCH_PLAN.md), [API Integration Contracts](docs/INTEGRATION_CONTRACTS.md), and the [OpenCode Go Execution Guide](docs/OPENCODE_EXECUTION_GUIDE.md).

## Technology direction (provisional)

| Area | Candidate | Decision status |
|---|---|---|
| Android application | Kotlin, Android SDK | Preferred |
| Android UI | Jetpack Compose | Preferred |
| Local API | Ktor Server or equivalent embedded server | Evaluate in Phase 0 |
| Dashboard | TypeScript web application | Preferred; framework to be selected |
| Persistence | Room / SQLite, DataStore | Evaluate by data type |
| Async/event model | Kotlin Coroutines and Flow | Preferred |
| Secrets | Android Keystore | Required where applicable |
| File access | Storage Access Framework (SAF) | Required baseline |
| USB | Android USB APIs / SAF provider access | Device and filesystem dependent |
| Tests | JUnit, Android instrumented tests, API/security tests | Required |

Technology choices are not dependency approvals. See the ADR process in [CONTRIBUTING.md](CONTRIBUTING.md).

## Roadmap

The project is delivered in gated phases:

- **Phase 0 — Research & Architecture:** repository audits, Android compatibility, threat model, licensing, ADRs, and test strategy.
- **Phase 1 — Android Server Foundation:** application skeleton, server state machine, foreground execution model, configuration, persistence.
- **Phase 2 — Security & LAN API:** pairing, authentication, sessions, authorization, secure transport, REST and WebSocket contracts.
- **Phase 3 — Web Dashboard:** responsive dashboard, device status, service controls, live events.
- **Phase 4 — Monitoring & File Server:** metrics, file operations, transfer history, SAF and USB OTG.
- **Phase 5 — Reliability & Service Management:** supervisor, health checks, crash handling, diagnostics and backup/restore.
- **Phase 6 — Ecosystem Integration:** Health, Automation, Launcher and Intelligence adapters.
- **Phase 7 — Optional Advanced Modules:** Linux userspace runtime, media services, remote access and AI-assisted diagnostics.

Each phase has exit criteria. A later phase must not silently bypass a failed security, compatibility, or reliability gate.

## Using OpenCode Go for development

OpenCode Go may be used as a development agent to accelerate implementation, but it is not the source of truth and does not replace review.

Recommended workflow:

1. Start each task from the current repository state and read `AGENTS.md`, `ROADMAP.md`, and the relevant design documents.
2. Give the agent one bounded task or a tightly related set of tasks with explicit acceptance criteria.
3. Require it to inspect existing code before editing and report the files it intends to change.
4. Require tests, build/lint results, and a concise implementation report.
5. Ask it to distinguish verified facts from assumptions and unresolved questions.
6. Review the diff yourself; do not accept broad rewrites or unrequested dependency additions.
7. Use a feature branch and pull request for implementation work. Do not push secrets, signing keys, tokens, private logs, or personal files.
8. Do not let an agent merge PRs, change repository settings, publish releases, or perform destructive operations without explicit approval.

A subscription or model choice does not guarantee correctness. Keep prompts bounded, preserve context in repository documentation, and validate all generated code locally and in CI.

## Repository structure (target)

```text
.
├── README.md
├── ROADMAP.md
├── TODO.md
├── AGENTS.md
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSE
└── docs/
    ├── ARCHITECTURE.md
    ├── RESEARCH_PLAN.md
    └── INTEGRATION_CONTRACTS.md
```

Implementation modules and build files will be added only after Phase 0 confirms the architecture and platform constraints.

## Security principles

- Least privilege and explicit user authorization.
- Authentication before administrative operations.
- No default internet-facing listener.
- No plaintext credential or token storage.
- No arbitrary shell endpoint.
- Input validation, bounded uploads, safe path handling, and rate limiting.
- Redaction of secrets and personal data from logs.
- Auditable service-control and file-write actions.
- Fail closed when authentication, authorization, or storage access cannot be verified.

Report vulnerabilities privately according to [SECURITY.md](SECURITY.md).

## Licensing

The project is licensed under **Apache License 2.0**. See [LICENSE](LICENSE).

Third-party dependencies, bundled binaries, web assets, and optional modules retain their own licenses and must be recorded in a third-party notices/SBOM process before distribution. The project license does not relicense third-party components.

## Status

No production functionality is claimed until implementation and device validation are completed. Progress is tracked in [TODO.md](TODO.md) and [ROADMAP.md](ROADMAP.md).

