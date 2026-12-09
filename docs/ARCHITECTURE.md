# System Architecture

**Status:** Proposed — pending Phase 0 validation.  
This document describes the intended boundaries, not implemented functionality.

## 1. Architectural goals

- Keep the Android application as the owner of its server lifecycle.
- Keep core APIs independent from optional service modules.
- Expose a small, versioned, authenticated control plane.
- Keep data local unless the user explicitly enables an integration.
- Use Android-supported permissions and storage APIs.
- Make all service-control actions auditable.
- Keep ecosystem clients loosely coupled.

## 2. Logical components

### Android application shell
Owns onboarding, user settings, permissions, server start/stop controls, foreground notification, and platform lifecycle integration.

### Server Core
Owns the server state machine, configuration, API lifecycle, client registry, event dispatch, and module registry.

### Security and policy layer
Owns pairing, authentication, sessions, authorization scopes, rate limiting, input validation, and audit events. No module should implement its own weaker authentication path.

### API layer
Exposes versioned REST endpoints and authenticated event streaming. The API layer calls domain services; it must not directly access arbitrary files or execute commands.

### Monitoring
Collects only metrics that Android exposes reliably. Each metric needs units, sampling semantics, availability behavior, and privacy classification.

### File service
Uses user-granted Storage Access Framework access. It streams content and enforces bounds, authorization, safe names, and transfer cancellation. It does not promise unrestricted filesystem access.

### USB adapter
Uses supported Android document providers and/or USB APIs according to device behavior. USB mass storage support is device-, provider-, permission-, and filesystem-dependent.

### Process and service supervisor
Manages only child processes and service modules that the application is authorized to launch. It enforces lifecycle, health checks, output limits, restart backoff, and crash-loop protection. It is not Docker and does not provide general process control over Android.

### Web Dashboard
A browser client of the same authenticated API. It is not a privileged backend and must not bypass authorization.

## 3. Trust boundaries

1. Android OS ↔ AlbkestrelOS Server application.
2. Browser/LAN client ↔ Server API.
3. Server Core ↔ optional service process.
4. Ecosystem client ↔ Server API.
5. AI/Automation proposal ↔ policy broker ↔ authorized adapter.

Every boundary needs authentication or platform permission, validation, bounded input, and auditability appropriate to its risk.

## 4. Server lifecycle

Proposed state machine:

```text
STOPPED -> STARTING -> RUNNING
                      |   |
                      |   +-> DEGRADED
                      |          |
                      +----------+
                                 |
RUNNING / DEGRADED -> STOPPING -> STOPPED
Any unrecoverable startup/runtime failure -> FAILED
FAILED -> STOPPED (after cleanup/reset)
```

State transitions must be explicit and tested. The app must communicate Android-imposed limitations honestly. A foreground service does not guarantee immunity from force-stop, OEM process management, battery restrictions, or reboot behavior.

## 5. API design principles

- Prefix all endpoints with `/api/v1`.
- Use stable resource identifiers, structured errors, and request IDs.
- Authenticate all non-public endpoints.
- Enforce scopes on every operation, not only in the UI.
- Validate content type, request size, file size, and path/document identifiers.
- Avoid exposing raw filesystem paths when SAF document URIs are the actual authority.
- Use WebSocket only after authentication and per-event authorization.
- Keep browser-origin policy restrictive.
- Version breaking contract changes.

Initial endpoint candidates are listed in [INTEGRATION_CONTRACTS.md](INTEGRATION_CONTRACTS.md).

## 6. Storage and data

- Room/SQLite may store configuration, metadata, transfer records, and audit indexes.
- DataStore may store non-secret preferences.
- Android Keystore should protect cryptographic keys where appropriate.
- User files remain in user-selected storage locations.
- Never store passwords or bearer tokens in plaintext.
- Define retention and deletion behavior for logs, history, and diagnostic bundles.

## 7. Process management constraints

The supervisor must not become an arbitrary shell gateway. Each managed service requires:
- a declared identity and version;
- verified origin/provenance;
- explicit install/enable consent;
- declared arguments and environment allowlist;
- bounded logs and resource expectations;
- start/stop/health semantics;
- uninstall and data-retention behavior;
- license and update policy.

Any native executable or Linux userspace runtime is deferred until a dedicated security and compatibility review.

## 8. Ecosystem integration

Server is a provider. Health, Automation, Launcher, and Intelligence are clients with distinct identities and scopes. Integration failure must not crash Server Core. See [INTEGRATION_CONTRACTS.md](INTEGRATION_CONTRACTS.md).

## 9. Observability

Use structured events with severity, timestamp, component, event code, and correlation ID. Redact credentials, tokens, personal file names where unnecessary, and private payloads. Logs must have size/retention limits and user-controlled export.

## 10. Open decisions

The following remain Phase 0 decisions:
- minimum supported Android API;
- target SDK and foreground service type strategy;
- embedded HTTP server framework;
- dashboard frontend framework and packaging;
- TLS/pairing model for local clients;
- metrics sampling interval and retention;
- USB/SAF compatibility envelope;
- process supervision and native binary policy.
