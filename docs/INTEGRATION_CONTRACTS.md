# Ecosystem API Integration Contracts

**Status:** Draft for Phase 0 review. No endpoint in this document is implemented yet.

## 1. Integration model

AlbkestrelOS Server is the provider of infrastructure status and approved service operations. Companion applications connect as independent clients over an authenticated, versioned API.

Clients:
- **Health:** reads server/device metrics and service health.
- **Automation:** subscribes to approved events and requests explicitly authorized actions.
- **Launcher:** reads availability/status and requests user-facing quick actions.
- **Intelligence:** reads redacted diagnostic context and proposes actions through policy controls.

No client receives implicit administrator access.

## 2. Client identity and authorization

Each client must have a distinct identity, independently revocable credentials, and minimum required scopes.

Initial scope candidates:

| Scope | Meaning | Intended client |
|---|---|---|
| `system.status.read` | Read server state and basic device status | All clients as needed |
| `metrics.read` | Read current and historical metrics | Health |
| `services.read` | Read service registry and health | Health, Launcher, Automation |
| `services.control` | Start/stop approved registered services | Launcher/Automation only with explicit grant |
| `files.read` | Read user-authorized file metadata/content | Explicitly approved clients only |
| `files.write` | Write to user-authorized storage | Explicitly approved clients only |
| `logs.read` | Read redacted logs | Intelligence, administrator |
| `events.subscribe` | Subscribe to permitted event categories | Health, Automation |
| `automation.execute` | Request a registered automation action | Automation |

Scopes are proposals. Final scopes must be reviewed against the threat model and actual feature requirements.

## 3. Endpoint candidates

All endpoints use `/api/v1` and require authentication unless explicitly designated as a minimal pairing/bootstrap endpoint.

### Read-only
- `GET /api/v1/system/status`
- `GET /api/v1/metrics/current`
- `GET /api/v1/metrics/history`
- `GET /api/v1/services`
- `GET /api/v1/services/{serviceId}`
- `GET /api/v1/logs`
- `GET /api/v1/events`

### Controlled operations
- `POST /api/v1/services/{serviceId}/start`
- `POST /api/v1/services/{serviceId}/stop`
- `POST /api/v1/files/transfers`
- `GET /api/v1/files/transfers/{transferId}`
- `DELETE /api/v1/files/transfers/{transferId}`
- `POST /api/v1/automation/requests`

These are design candidates, not final routes. File access must reference user-authorized document roots and opaque identifiers rather than trusting arbitrary filesystem paths.

## 4. Event model

Candidate event envelope:

```json
{
  "schemaVersion": 1,
  "eventId": "opaque-id",
  "timestamp": "RFC3339 timestamp",
  "type": "service.state.changed",
  "severity": "info",
  "correlationId": "opaque-id",
  "payload": {}
}
```

Event payloads must be schema-validated, bounded, and filtered by client scope. Do not include credentials, private file contents, or unnecessary personal data.

Candidate events:
- `server.state.changed`
- `metrics.threshold.crossed`
- `service.state.changed`
- `service.health.changed`
- `file.transfer.progress`
- `file.transfer.completed`
- `file.transfer.failed`
- `security.session.revoked`

## 5. Automation action safety

Automation requests must refer to registered action identifiers. They must not accept arbitrary shell commands, executable paths, or unbounded scripts.

A request should include:
- action identifier;
- validated typed parameters;
- requesting client identity;
- correlation/idempotency key;
- user approval state when required.

Server validates policy, scopes, parameters, rate limits, and current state before dispatch. High-impact actions require explicit user confirmation. Every accepted, rejected, and completed request is audited.

## 6. Intelligence safety

Intelligence receives only the minimum redacted context required for a diagnostic request. It may summarize, classify, and propose typed actions. It may not:
- access private app databases directly;
- execute arbitrary shell commands;
- invoke arbitrary Binder services;
- bypass Android permissions;
- alter service configuration without policy authorization;
- silently persist or transmit user data.

Execution follows: AI proposes → policy evaluates → permission broker authorizes → constrained adapter executes → audit records result.

## 7. Versioning and compatibility

- API path versioning begins at `v1`.
- Additive fields should be optional and documented.
- Breaking changes require a new major API version or explicit migration.
- Clients must handle unknown optional fields and unavailable metrics.
- Server exposes API and capability versions during pairing/status discovery.
- Client credentials can be revoked independently.

## 8. Failure isolation

A failed client, subscription, or optional integration must not crash Server Core. Events should be bounded and clients must reconnect with backoff. Server must not queue unbounded event history for disconnected clients.

## 9. Open questions

- Pairing method and administrator confirmation UX.
- TLS certificate provisioning and trust on first use.
- Client credential storage and rotation.
- Event delivery guarantees and retention.
- Whether local IPC can be used for same-device clients in a later AOSP-integrated build.
- API schema format and generated Kotlin client strategy.
