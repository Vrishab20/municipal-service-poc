# Quickstart Validation Guide

**Feature**: `001-service-request-mgmt`  
**Date**: 2026-11-29  
**Contracts**: [contracts/openapi.yaml](./contracts/openapi.yaml)  
**Data model**: [data-model.md](./data-model.md)

This guide validates the POC after implementation. It is not an implementation walkthrough.

## Prerequisites

- Node.js 22 LTS
- npm (or pnpm/yarn consistently with the repo)
- Repository checked out on branch `001-service-request-mgmt`
- Local `.env` created from `.env.example` (staff seed passwords, `AUTH_SECRET`, database URL) — never commit secrets

## Setup (expected after implement)

```bash
npm install
npx prisma migrate dev
npx prisma db seed
npm run dev
```

Expected: app listening locally (URL printed by Next.js). Seed includes ≥10 fictional requests, sample categories/departments, and staff users for each role.

## Automated checks

```bash
npm test                 # Vitest unit + integration + contract
npm run test:e2e         # Playwright journeys
npm run test:a11y        # or e2e project including axe on P1 pages
```

Expected: suites pass; failures block merge (constitution VI).

## Manual demo scenarios

### 1. Resident submit + confirmation (SC-001, FR-001, FR-002)

1. Open public submit page.
2. Enter category, description, public-facing location (optional email/phone).
3. Submit.

**Expect**: Unique `MSR-…` reference and confirmation. Missing required fields show clear errors without creating a request.

### 2. Resident public lookup (SC-002, FR-003, FR-004)

1. Look up the new reference.
2. Resolve a copy of the request as staff (scenario 4) and look up again.

**Expect**: Only status, category, public location, last updated, and (when Resolved) public resolution outcome. No notes, staff names, contact PII, or full history.

### 3. Service desk triage (SC-003, FR-006–FR-008)

1. Sign in as service desk seed user.
2. Filter Submitted requests; open one; set priority; assign department (send `version`).

**Expect**: Status Assigned; history shows priority and department with actor and time.

### 4. Department progress + resolve (SC-004, FR-009, FR-010)

1. Sign in as department staff for that department.
2. Move Assigned → In Progress (with `version`).
3. Attempt resolve without public outcome → rejected.
4. Resolve with public outcome; omit internal summary.

**Expect**: Resident lookup shows Resolved + public outcome; internal summary/notes absent from public view.

### 5. Supervisor metrics + export (SC-005, FR-014, FR-015)

1. Sign in as supervisor.
2. Open metrics; confirm open counts and breakdowns match seed + your changes.
3. Export CSV for a filter.

**Expect**: Metrics match; CSV has no email/phone columns or values.

### 6. Access denial (SC-006, FR-018)

1. While logged out (or as resident-only browser), call staff URLs/APIs.

**Expect**: 401/403 or login redirect; no staff data leakage.

### 7. Concurrent edit conflict (SC-009, FR-023)

1. Open same request as two staff sessions; note `version`.
2. Save a change in session A.
3. Attempt save in session B with stale `version`.

**Expect**: 409 with refresh message; A’s change preserved; history has only successful update.

### 8. Possible duplicate (FR-016)

1. Flag request B as possible duplicate of A.

**Expect**: Both remain independent; relationship visible to staff only.

### 9. Keyboard / accessibility spot-check (SC-008, FR-020)

1. Complete submit, lookup, assign, and resolve using keyboard only.
2. Confirm status/priority are not color-only.

**Expect**: Flows completable; axe automated checks clean on those pages.

### 10. Notification preview (FR-017, FR-005)

1. Resolve a request that has optional contact.

**Expect**: Staff see notification preview record; no real message sent. If notifier forced to fail in a test double, resolve still succeeds.

## Pilot cleanup (FR-024)

At pilot end:

1. Stop the app.
2. Delete SQLite database file(s), local export downloads, and backups.
3. Optionally keep anonymized aggregate statistics only.
4. Document completion in `docs/pilot-cleanup.md` checklist.
5. Confirm no real resident data was ever loaded.

## Traceability map (validation ↔ requirements)

| Scenario | FR / SC |
|----------|---------|
| Submit | FR-001, FR-002, SC-001 |
| Public lookup | FR-003, FR-004, SC-002 |
| Triage | FR-006–FR-008, SC-003 |
| Resolve | FR-009, FR-010, SC-004 |
| Metrics/export | FR-014, FR-015, SC-005 |
| AuthZ | FR-018, SC-006 |
| History | FR-012, SC-007 |
| A11y | FR-020, SC-008 |
| Conflict | FR-023, SC-009 |
| Retention cleanup | FR-024 |
