# OpenCode Go — Development Execution Guide

This guide defines how to use OpenCode Go efficiently on this repository while preserving engineering control. OpenCode Go is an implementation assistant; the repository's requirements, tests, and maintainer review remain authoritative.

## Recommended operating model

Use OpenCode Go for:
- repository exploration and bounded technical audits;
- implementing one roadmap task or a small coherent batch;
- generating unit/integration tests;
- fixing a reproducible defect;
- updating documentation and ADRs;
- reviewing diffs for regressions, security issues, and missing tests.

Do not use one giant prompt asking the agent to build the entire platform. Split work by phase and acceptance criteria.

## Standard task prompt

Copy and adapt this template for each task:

```text
PROJECT: AlbkestrelOS Server
CURRENT PHASE: [phase and task ID]
SOURCE OF TRUTH: README.md, ROADMAP.md, TODO.md, AGENTS.md,
and the relevant docs/architecture/security documents.

TASK:
[One bounded task. State the exact desired outcome.]

CONTEXT:
[Relevant files, prior decisions, issue link, current branch/commit.]

SCOPE:
- Allowed files/modules: [...]
- Required behavior: [...]
- Required tests: [...]

NON-GOALS:
- Do not implement unrelated roadmap phases.
- Do not add dependencies without a documented evaluation.
- Do not change public API/security boundaries unless explicitly included.
- Do not copy code from Home Droid or another repository.
- Do not change repository settings, secrets, signing, or release configuration.

ACCEPTANCE CRITERIA:
1. [...]
2. [...]
3. [...]

VALIDATION:
- Run the relevant unit tests.
- Run Android build/lint checks when an Android project exists.
- Run security and static checks relevant to the change.
- Report exact commands, exit codes, and skipped checks.

GIT SAFETY:
- Work on the current authorized feature branch.
- Preserve unrelated user changes.
- Do not commit, push, merge, or release unless explicitly authorized.

FINAL REPORT:
1. Status: PASS / PARTIAL / BLOCKED / FAIL
2. Files changed
3. Implementation summary
4. Tests and exact results
5. Security/licensing impact
6. Known limitations and assumptions
7. Git status and commit/push status
```

## Efficient task sizing

A useful task should usually fit one of these categories:
- one research deliverable;
- one ADR;
- one module or API contract;
- one behavior plus its tests;
- one isolated defect and regression test.

If the task touches authentication, storage permissions, process execution, network exposure, or cryptography, keep it isolated and require a separate security review.

## Suggested sequence for Phase 0

1. Ask OpenCode Go to inspect the repository and produce a read-only inventory.
2. Ask it to audit Home Droid, recording evidence and file paths without copying code.
3. Audit each candidate AlbkestrelOS repository separately.
4. Compare findings and classify REUSE / ADAPT / REFERENCE ONLY / REJECT.
5. Draft Android compatibility and lifecycle findings.
6. Draft threat model and permission matrix.
7. Compare server and dashboard technologies.
8. Draft ADRs based on evidence.
9. Run a maintainer review of all Phase 0 deliverables.
10. Only then begin Phase 1 implementation.

## Model and subscription discipline

- Select the model appropriate to task complexity and the options available in the OpenCode Go subscription.
- Use stronger reasoning for architecture, threat modeling, complex debugging, and security review.
- Use faster/cheaper models for bounded documentation edits, simple tests, and mechanical changes when quality is sufficient.
- Do not assume the subscription's current limits, model list, or pricing are fixed; check the current OpenCode account/product information.
- Keep prompts self-contained and point to repository files rather than relying on long chat history.
- Avoid parallel agents editing the same files or branch.
- Require a human review of every security-sensitive diff.

## Never provide to an agent

- GitHub personal access tokens;
- signing keystores or passwords;
- production credentials;
- private user files or health data;
- unredacted logs containing tokens, IPs, or personal information.

Use local environment secrets and documented secret managers where necessary. Never paste secrets into prompts or commit them.

## Completion standard

A task is not complete because the agent says it is complete. It is complete only when:
- the diff matches the requested scope;
- tests and validation are evidenced;
- security and licensing implications are recorded;
- documentation and TODO state are updated;
- a maintainer has reviewed and accepted the result.
