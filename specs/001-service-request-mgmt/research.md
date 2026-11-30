# Research: Municipal Service Request Management

**Feature**: `001-service-request-mgmt`  
**Date**: 2026-11-29

## 1. Application architecture

**Decision**: Single Next.js (App Router) TypeScript application with explicit layered modules: `domain` → `application` → `infrastructure` → `ui` / `api`.

**Rationale**: Constitution requires modular boundaries and channel-neutral domain rules. One deployable keeps the POC maintainable while still isolating lifecycle, authorization, and audit logic from UI frameworks. Domain services can later be reused by phone/kiosk adapters without rewriting rules.

**Alternatives considered**:
- Separate FastAPI + React SPA — stronger service split, higher ops and duplication for a small pilot.
- NestJS modular monolith — good structure, heavier boilerplate than needed for POC demo velocity.
- Serverless-only functions without a domain layer — risks scattering BR/FR rules across handlers (fails modularity gate).

## 2. Language and runtime

**Decision**: TypeScript 5.x on Node.js 22 LTS.

**Rationale**: End-to-end typing across UI, API, and domain improves maintainability and makes FR IDs easier to trace in tests. Shared Zod schemas enforce validation at trust boundaries (constitution Security).

**Alternatives considered**:
- Python/Django — excellent admin patterns; weaker shared typing with a modern accessible frontend unless two languages are used.
- Java/Spring — strong enterprise fit; slower POC iteration for this team context.

## 3. Persistence

**Decision**: SQLite via Prisma ORM for the POC, with a schema designed for a painless later move to PostgreSQL (no SQLite-specific SQL in domain code).

**Rationale**: Zero external database process for demos; Prisma migrations document the data model; fictional pilot data (FR-022/FR-024) fits file-backed storage. Easy pilot-end wipe (delete DB file + documented cleanup).

**Alternatives considered**:
- PostgreSQL from day one — more production-like; adds local ops without pilot benefit.
- Document store — poorer fit for relational history, filters, and supervisor aggregates.

## 4. Optimistic concurrency (FR-023)

**Decision**: Integer `version` on `ServiceRequest`; staff mutating APIs require the version last loaded; updates use atomic `updateMany`/`update` filtered by `id` + `version` and increment version; conflict → HTTP **409 Conflict** with a clear refresh message. Only successful updates append history.

**Rationale**: Matches client Option B (block stale saves). Integer version avoids timestamp precision issues. Prisma `updateMany` + `count === 0` (or `update` + P2025 with existence check) is the documented pattern.

**Alternatives considered**:
- Last-write-wins — rejected by client.
- Pessimistic row locks — unnecessary complexity for POC concurrency volume.
- ETag/`If-Match` only — also valid; body `version` is clearer for form-driven staff UI.

## 5. Authentication and authorization

**Decision**:
- **Residents**: No account; submit and lookup are public endpoints with privacy-filtered responses (FR-003/004).
- **Staff**: Auth.js (NextAuth) Credentials provider with seeded fictional users (service desk, department-scoped staff, supervisor). Passwords only in local `.env` (never committed). Role + department claims enforced in application services on every staff mutation and query.

**Rationale**: Constitution role separation and POC exclusion of real IdPs (FR-022). Seeded users enable demo of FR-018 matrix without municipal SSO.

**Alternatives considered**:
- OAuth/OIDC enterprise IdP — out of POC scope.
- Role toggle without auth — fails Security gate (staff capabilities reachable from public paths).

## 6. API style

**Decision**: JSON REST under `/api/v1/...` with OpenAPI contract; Next.js Route Handlers call application services (no business rules in handlers).

**Rationale**: Clear trust boundary for authZ tests; contract tests against OpenAPI; UI and future channels share the same application layer.

**Alternatives considered**:
- Server Actions only — fine for UI, weaker explicit contract for privacy/auth testing.
- GraphQL — overkill for POC resource shape.

## 7. Notifications (FR-017)

**Decision**: In-process `NotificationRecorder` that persists a `NotificationRecord` (preview) when resolve occurs and contact exists; no external SMTP/SMS. Submission/lookup do not depend on this component (FR-005).

**Rationale**: Client allows demo without messaging real people; essential paths remain resilient if notifier fails (catch and surface staff warning, still resolve).

**Alternatives considered**:
- Real email provider — out of scope / risks real PII sends.
- Skip notification entirely — would drop Should-have BR-12 demo.

## 8. Export (FR-015)

**Decision**: CSV download of filtered operational columns; schema explicitly omits email/phone; server-side column allowlist (never client-selected PII columns).

**Rationale**: Client Option B — always exclude contact from POC exports.

**Alternatives considered**:
- XLSX — unnecessary dependency.
- Client-side CSV from full JSON — risk of leaking PII fields present in staff detail payloads.

## 9. Testing strategy

**Decision**:
- **Vitest**: domain unit tests (transitions, authZ matrix, privacy projections, version conflicts).
- **Vitest + Prisma test DB**: application/API integration and contract tests.
- **Playwright**: critical e2e journeys (submit, lookup, triage, resolve, supervisor metrics, conflict).
- **axe** via Playwright: automated a11y on primary flows; manual AT pass checklist in quickstart (FR-020).

**Rationale**: Constitution Automated Testing is non-negotiable; map tests to FR/BR IDs in names or metadata.

## 10. Accessibility approach

**Decision**: Semantic HTML forms, visible labels, status/priority text + icon (not color alone), keyboard-complete flows, automated axe gates on P1 journeys.

**Rationale**: Constitution WCAG 2.2 AA; SC-008.

## 11. Reference numbers

**Decision**: Human-readable unique references `MSR-YYYYMMDD-XXXX` (daily sequence), uniqueness enforced in DB; opaque to authorization (possession of reference grants public lookup of privacy-filtered view only).

**Rationale**: Meets BR-02; easy for demo verbal sharing; not a secret for staff data.

## 12. Supervisor metrics

**Decision**: Compute open counts and breakdowns with SQL/`groupBy`; average resolution time = mean of `(firstResolvedAt - submittedAt)` for requests that have a first resolution; empty set shows explicit empty state (not zero pretending to be a mean).

**Rationale**: Matches spec assumption; reopen does not rewrite first-resolution metric interval.
