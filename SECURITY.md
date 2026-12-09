# Security Policy

## Security posture

AlbkestrelOS Server is intended to manage personal files, device status, and locally managed services. Security defects may expose private data or permit unauthorized control of the device. Treat security reports seriously.

The project is currently in Phase 0. A complete production security process will be refined before public releases.

## Supported versions

No production release is currently declared supported. Once releases exist, this section will list supported versions and security update windows.

## Reporting a vulnerability

Please do not publish exploitable details in a public issue.

Use GitHub's private vulnerability reporting feature for this repository if enabled. If it is unavailable, contact the repository maintainer through a private channel listed on the GitHub profile. Include:
- affected commit, branch, or release;
- Android version and device, if relevant;
- impact and realistic attack conditions;
- minimal reproduction steps or proof of concept;
- suggested mitigation, if known.

Do not include real credentials, private user files, or other people's personal data in a report.

## Expected handling

The maintainer will acknowledge a report when reasonably possible, assess severity and reproducibility, coordinate a fix, and publish an advisory after a mitigation is available. Do not assume a specific response-time SLA until a formal security response process is established.

## Security design requirements

- Least privilege and explicit authorization.
- Authentication for all administrative operations.
- No public internet listener by default.
- No arbitrary shell command API.
- Safe file path handling and bounded streaming.
- Secrets excluded from logs and diagnostic exports.
- Secure session lifecycle and revocation.
- Dependency and binary provenance/license review.
- AI and automation actions must pass through a policy and permission boundary.
