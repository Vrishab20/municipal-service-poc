# Municipal Service Request Management Constitution

## Core Principles

### I. Security by Design
All features MUST treat security as a first-class requirement, not a
post-implementation checklist. Authentication and authorization MUST be
enforced at every trust boundary (API, UI route, background job, and
integration webhook). Secrets, credentials, and signing keys MUST NEVER
appear in source control, client bundles, logs, or error responses.
Input from residents, staff, and external systems MUST be validated and
sanitized before use. Privilege elevation, administrative actions, and
status changes that affect public service delivery MUST be auditable.
Rationale: Municipal systems handle identity, location, and service data
that are high-value targets; breaches erode public trust and create
legal exposure.

### II. Privacy & Data Minimization
The system MUST collect, store, and expose only the personal data
required to fulfill a documented business purpose. Personally
identifiable information (PII) MUST be classified, access-controlled,
and retained only for the period defined by policy. Features that
display or export resident data MUST apply least-privilege access and
mask or redact fields by default when full values are not required.
Logs, analytics, and support tooling MUST NOT persist unnecessary PII.
Data subject access, correction, and deletion workflows MUST be
implementable without ad-hoc database edits. Rationale: Residents and
staff expect civic systems to protect private information and honor
statutory privacy obligations.

### III. Accessibility for All Residents
User-facing interfaces MUST meet WCAG 2.2 Level AA for perception,
operability, understandability, and robustness. Interactive flows
(submit request, track status, staff triage) MUST be completable via
keyboard alone and MUST expose correct accessible names, roles, and
states to assistive technologies. Color MUST NOT be the sole means of
conveying status or severity. Content MUST remain usable at common
zoom and text-size settings. New UI MUST be verified with automated
accessibility checks and at least one manual assistive-technology pass
before release. Rationale: Municipal services MUST be usable by every
resident, including people with disabilities and older adults.

### IV. Modular Architecture
Features MUST be delivered as cohesive modules with clear boundaries
(domain, application, infrastructure) rather than as cross-cutting
monoliths. Modules MUST expose well-defined interfaces; other modules
MUST depend on those interfaces, not on internal implementations.
Shared kernels MUST remain small and purpose-driven—no catch-all
utility dumps. Cross-cutting concerns (auth, audit, notifications)
MUST be injected through shared contracts, not copy-pasted. New
service-request types, channels, or departments MUST be addable by
extending modules without rewriting unrelated flows. Rationale:
Municipal needs evolve by department and channel; modularity keeps
change local and reviewable.

### V. Maintainability
Code and documentation MUST remain understandable to engineers who did
not author them. Naming, structure, and comments MUST express domain
intent (request, assignment, SLA, resolution)—not incidental framework
details. Complexity MUST be justified in the feature plan; unexplained
cleverness is rejected in review. Deprecated paths MUST have a removal
plan and MUST NOT accumulate indefinitely. Operational runbooks for
common failures (intake outage, notification failure, stuck assignment)
MUST stay current with the code they describe. Rationale: Civic
software outlives individual contributors and vendor contracts;
maintainability is continuity of service.

### VI. Automated Testing (NON-NEGOTIABLE)
Behavior that implements a business rule, authorization decision,
privacy control, or accessibility-critical interaction MUST be covered
by automated tests before the change is merged. Tests MUST be written
or updated in the same change set as the production code they protect.
Unit tests cover domain rules; integration/contract tests cover API and
persistence boundaries; end-to-end tests cover critical resident and
staff journeys. Flaky tests MUST be quarantined or fixed—they MUST NOT
be ignored. CI MUST block merge when required suites fail. Rationale:
Regression in civic workflows harms residents directly; automated
tests are the durable proof that requirements still hold.

### VII. Requirements Traceability
Every implementable requirement in specs and tasks MUST carry a stable
identifier that maps to acceptance criteria, tests, and (where
applicable) audit or compliance controls. Implementation PRs MUST
reference the requirement IDs they satisfy. Orphan code that cannot be
traced to an approved requirement MUST NOT ship. When a requirement
changes, linked tests and docs MUST be updated in the same initiative.
Traceability matrices or equivalent links MUST be reviewable during
planning and before release. Rationale: Municipal delivery requires
demonstrable alignment between what was approved, what was built, and
what was verified.

## Municipal Operational Constraints

- **Public accountability**: Status transitions, assignments, and
  closures that affect a resident request MUST produce an immutable
  audit record (who, what, when, prior/new state).
- **Role separation**: Resident, staff, supervisor, and system roles
  MUST be distinct; staff capabilities MUST NOT be reachable through
  resident credentials or public endpoints.
- **Channel neutrality**: Business rules for intake, prioritization,
  and SLA MUST live in shared domain logic so web, phone, kiosk, or
  partner channels cannot diverge silently.
- **Resilience of essential paths**: Request submission and status
  lookup MUST degrade gracefully when non-critical dependencies
  (notifications, analytics) fail.
- **Compliance readiness**: Designs MUST assume future records,
  retention, and disclosure requests; storage and export shapes MUST
  support those processes without emergency schemas.

## Development Workflow & Quality Gates

1. **Specify before build**: Features start as approved specs with
   requirement IDs, acceptance criteria, privacy notes, and
   accessibility expectations.
2. **Plan against principles**: Implementation plans MUST state how
   Security, Privacy, Accessibility, Modularity, Maintainability,
   Testing, and Traceability are satisfied—or explicitly justify a
   time-boxed exception.
3. **Task decomposition**: Tasks MUST map to requirement IDs and name
   the automated tests that will prove completion.
4. **Review gates**: Pull requests MUST be checked for principle
   compliance, missing tests, PII leakage risk, and accessibility
   regressions before merge.
5. **Release readiness**: A change is releasable only when required CI
   suites pass, traceability links are intact, and audit-sensitive
   paths have verified logging.

## Governance

This constitution supersedes informal team habits and conflicting
guidance in ad-hoc docs. Amendments MUST be proposed with a written
rationale, impact on existing specs/plans, and a migration note for
in-flight work. Versioning follows semantic rules: MAJOR for removed
or incompatible principle changes; MINOR for new principles or
materially expanded rules; PATCH for clarifications and non-semantic
edits. All pull requests and design reviews MUST verify compliance
with the Core Principles. Justified exceptions MUST be time-bounded,
recorded against requirement IDs, and revisited before the exception
expires. Spec Kit artifacts (spec, plan, tasks, checklists) are the
runtime guidance vehicles; they MUST NOT contradict this document.

**Version**: 1.0.0 | **Ratified**: 2026-11-29 | **Last Amended**: 2026-11-29
