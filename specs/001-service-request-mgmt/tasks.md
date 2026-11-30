---
description: "Task list for municipal service request management POC"
---

# Tasks: Municipal Service Request Management

**Input**: Design documents from `/specs/001-service-request-mgmt/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md

**Tests**: Included — constitution VI (Automated Testing NON-NEGOTIABLE) and plan.md testing strategy require Vitest + Playwright (+ axe) with FR IDs in titles.

**Organization**: Tasks grouped by user story for independent implementation and validation.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no incomplete dependencies)
- **[Story]**: US1–US7 map to spec.md user stories
- Exact file paths included in every task

## Path Conventions

Web app layout from plan.md: `app/`, `src/`, `prisma/`, `tests/`, `docs/` at repository root.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Initialize Next.js/TypeScript project skeleton and tooling

- [ ] T001 Create directory layout `app/(public)/`, `app/(staff)/`, `app/api/v1/`, `src/domain/`, `src/application/`, `src/infrastructure/`, `src/ui/`, `prisma/`, `tests/unit/`, `tests/integration/`, `tests/contract/`, `tests/e2e/`, `docs/` per plan.md
- [ ] T002 Initialize Next.js App Router TypeScript app with package.json dependencies (Next.js, React, Auth.js/NextAuth, Prisma, Zod, Vitest, Playwright, axe-core) at repository root
- [ ] T003 [P] Add ESLint + Prettier config in `eslint.config.mjs` and `.prettierrc`
- [ ] T004 [P] Add `.env.example` with `DATABASE_URL`, `AUTH_SECRET`, and seed staff password placeholders (no real secrets) at repository root
- [ ] T005 [P] Configure Vitest in `vitest.config.ts` and Playwright in `playwright.config.ts`
- [ ] T006 [P] Update `README.md` with install/dev/test commands pointing to `specs/001-service-request-mgmt/quickstart.md`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Shared schema, auth, domain primitives, and API shell — blocks all user stories

**⚠️ CRITICAL**: No user story work until this phase completes

- [ ] T007 Define Prisma models Category, Department, StaffUser, ServiceRequest, InternalNote, ChangeHistoryEntry, NotificationRecord in `prisma/schema.prisma` citing data-model.md fields `ServiceRequest.referenceNumber`, `ServiceRequest.version`, `ServiceRequest.status`, `ServiceRequest.priority`, `ServiceRequest.publicLocation`, `ServiceRequest.contactEmail`, `ServiceRequest.contactPhone`, `ServiceRequest.publicResolutionOutcome`, `ServiceRequest.internalResolutionSummary`, `ServiceRequest.possibleDuplicateOfId`, `ServiceRequest.firstResolvedAt`, `StaffUser.role`, `StaffUser.departmentId`
- [ ] T008 Create initial Prisma migration and client helper in `prisma/migrations/` and `src/infrastructure/db/prisma.ts`
- [ ] T009 [P] Implement domain enums and status transition rules in `src/domain/request-status.ts` per data-model.md state transitions and FR-009
- [ ] T010 [P] Implement staff authorization matrix helpers in `src/domain/authorization.ts` per FR-018 / data-model.md Authorization overlay
- [ ] T011 [P] Implement public projection mapper in `src/domain/public-projection.ts` allowlisting only FR-003 fields
- [ ] T012 [P] Implement reference number generator `MSR-YYYYMMDD-XXXX` in `src/domain/reference-number.ts` citing data-model.md `ServiceRequest.referenceNumber`
- [ ] T013 Implement Auth.js Credentials provider and session callbacks in `src/infrastructure/auth/auth.ts` and `app/api/auth/[...nextauth]/route.ts` for StaffUser roles
- [ ] T014 [P] Add staff route protection middleware in `middleware.ts` for `app/(staff)/*` paths
- [ ] T015 [P] Create shared Zod error mapper and HTTP helpers (400/401/403/404/409) in `src/infrastructure/http/errors.ts`
- [ ] T016 [P] Create accessible UI primitives (labeled inputs, StatusBadge with text not color-only) in `src/ui/StatusBadge.tsx` and `src/ui/FormField.tsx`
- [ ] T017 Implement seed script with fictional categories, departments, staff users, and ≥10 sample requests in `prisma/seed.ts`
- [ ] T018 [P] Write unit tests for status transitions and authZ matrix in `tests/unit/request-status.test.ts` and `tests/unit/authorization.test.ts` (FR-009, FR-018)

**Checkpoint**: Foundation ready — user stories can proceed

---

## Phase 3: User Story 1 — Resident submits a service request (Priority: P1) 🎯 MVP

**Goal**: Residents submit category, description, public location, optional contact; receive unique reference confirmation

**Independent Test**: Submit valid request → unique `MSR-…` + confirmation; omit required field → clear error, no create (spec US1)

### Tests for User Story 1

- [ ] T019 [P] [US1] Contract test POST `/api/v1/requests` request/response shapes in `tests/contract/submit-request.test.ts` against `contracts/openapi.yaml`
- [ ] T020 [P] [US1] Integration test submit success and validation failures in `tests/integration/submit-request.test.ts` (FR-001, FR-002)

### Implementation for User Story 1

- [ ] T021 [US1] Implement Zod `SubmitRequestBody` schema in `src/application/dto/submit-request.ts` citing data-model.md `ServiceRequest.categoryId`, `ServiceRequest.description`, `ServiceRequest.publicLocation`, `ServiceRequest.contactEmail`, `ServiceRequest.contactPhone`
- [ ] T022 [US1] Implement `submitRequest` use case in `src/application/submit-request.ts` setting `ServiceRequest.status=SUBMITTED`, generating `referenceNumber`, initializing `version=0`
- [ ] T023 [US1] Implement Prisma repository create in `src/infrastructure/repos/service-request-repo.ts`
- [ ] T024 [US1] Implement POST handler in `app/api/v1/requests/route.ts`
- [ ] T025 [US1] Build accessible submit page in `app/(public)/submit/page.tsx` using `src/ui/FormField.tsx`
- [ ] T026 [US1] Show confirmation with reference number on `app/(public)/submit/confirmation/page.tsx`

**Checkpoint**: US1 independently demonstrable (SC-001)

---

## Phase 4: User Story 2 — Resident checks request progress (Priority: P1)

**Goal**: Lookup by reference returns privacy-filtered public view only

**Independent Test**: Valid reference shows allowlisted fields; notes/PII/history absent; unknown reference → generic 404 (spec US2)

### Tests for User Story 2

- [ ] T027 [P] [US2] Contract test GET `/api/v1/requests/public/{referenceNumber}` in `tests/contract/public-lookup.test.ts`
- [ ] T028 [P] [US2] Unit test public projection excludes forbidden fields in `tests/unit/public-projection.test.ts` (FR-003, FR-004)
- [ ] T029 [P] [US2] Integration test lookup success/404 and PII absence in `tests/integration/public-lookup.test.ts`

### Implementation for User Story 2

- [ ] T030 [US2] Implement `getPublicRequest` use case in `src/application/get-public-request.ts` using `src/domain/public-projection.ts`
- [ ] T031 [US2] Implement GET handler in `app/api/v1/requests/public/[referenceNumber]/route.ts`
- [ ] T032 [US2] Build accessible status lookup page in `app/(public)/status/page.tsx`

**Checkpoint**: US1+US2 resident loop works without staff UI

---

## Phase 5: User Story 3 — Service desk triages and assigns (Priority: P1)

**Goal**: Staff search/filter; assign/reassign department; set priority; history recorded; OCC via version

**Independent Test**: Service desk assigns Submitted → Assigned with priority; history shows actor; stale version → 409 (spec US3 + FR-023)

### Tests for User Story 3

- [ ] T033 [P] [US3] Contract tests for GET `/staff/requests`, GET `/staff/requests/{id}`, POST `/staff/requests/{id}/assign` in `tests/contract/staff-triage.test.ts`
- [ ] T034 [P] [US3] Integration tests for filter, assign, reassign, and 409 stale version in `tests/integration/staff-triage.test.ts` (FR-006–FR-008, FR-012, FR-023)

### Implementation for User Story 3

- [ ] T035 [US3] Implement append-only history writer in `src/application/record-history.ts` citing data-model.md `ChangeHistoryEntry.field`, `ChangeHistoryEntry.fromValue`, `ChangeHistoryEntry.toValue`, `ChangeHistoryEntry.actorStaffUserId`
- [ ] T036 [US3] Implement optimistic update helper (id+version increment) in `src/infrastructure/repos/service-request-repo.ts` citing `ServiceRequest.version`
- [ ] T037 [US3] Implement `listStaffRequests` and `getStaffRequest` in `src/application/list-staff-requests.ts` and `src/application/get-staff-request.ts` with department scoping
- [ ] T038 [US3] Implement `assignRequest` use case in `src/application/assign-request.ts` citing `ServiceRequest.departmentId`, `ServiceRequest.priority`, status transition to ASSIGNED
- [ ] T039 [US3] Implement GET/POST handlers in `app/api/v1/staff/requests/route.ts`, `app/api/v1/staff/requests/[id]/route.ts`, `app/api/v1/staff/requests/[id]/assign/route.ts`
- [ ] T040 [US3] Build staff login page in `app/(staff)/login/page.tsx`
- [ ] T041 [US3] Build staff request list/filter UI in `app/(staff)/requests/page.tsx`
- [ ] T042 [US3] Build assign/reassign + priority controls on `app/(staff)/requests/[id]/page.tsx` sending `version`

**Checkpoint**: Triage path demoable (SC-003, SC-007, SC-009 partial)

---

## Phase 6: User Story 4 — Department staff update progress and resolve (Priority: P1)

**Goal**: Department staff progress and resolve with mandatory public outcome; internal notes staff-only; reopen for desk/supervisor

**Independent Test**: Assigned→In Progress→Resolved with public outcome; resolve without outcome rejected; notes not on public lookup (spec US4)

### Tests for User Story 4

- [ ] T043 [P] [US4] Contract tests for progress/resolve/reopen/notes in `tests/contract/staff-progress.test.ts`
- [ ] T044 [P] [US4] Integration tests for resolve validation, notes privacy, reopen, department authZ denial in `tests/integration/staff-progress.test.ts` (FR-009–FR-011)

### Implementation for User Story 4

- [ ] T045 [US4] Implement `progressRequest` in `src/application/progress-request.ts` (ASSIGNED→IN_PROGRESS)
- [ ] T046 [US4] Implement `resolveRequest` in `src/application/resolve-request.ts` requiring `ServiceRequest.publicResolutionOutcome`; optional `ServiceRequest.internalResolutionSummary`; set `firstResolvedAt`/`resolvedAt` per data-model.md
- [ ] T047 [US4] Implement `reopenRequest` in `src/application/reopen-request.ts` (RESOLVED→IN_PROGRESS) for SERVICE_DESK/SUPERVISOR
- [ ] T048 [US4] Implement `addInternalNote` in `src/application/add-internal-note.ts` citing data-model.md `InternalNote.body`, `InternalNote.authorStaffUserId`
- [ ] T049 [US4] Implement handlers in `app/api/v1/staff/requests/[id]/progress/route.ts`, `resolve/route.ts`, `reopen/route.ts`, `notes/route.ts`
- [ ] T050 [US4] Extend `app/(staff)/requests/[id]/page.tsx` with progress, resolve (public outcome required), notes, reopen actions
- [ ] T051 [US4] Ensure public lookup shows `publicResolutionOutcome` when Resolved via existing US2 path

**Checkpoint**: Full lifecycle P1 complete (SC-004)

---

## Phase 7: User Story 5 — Supervisor monitors workload and performance (Priority: P2)

**Goal**: Metrics overview and CSV export without email/phone

**Independent Test**: Metrics match sample set; CSV has no contact columns (spec US5)

### Tests for User Story 5

- [ ] T052 [P] [US5] Contract tests for `/supervisor/metrics` and export in `tests/contract/supervisor.test.ts`
- [ ] T053 [P] [US5] Integration tests for metrics math and CSV column allowlist excluding contactEmail/contactPhone in `tests/integration/supervisor.test.ts` (FR-014, FR-015)

### Implementation for User Story 5

- [ ] T054 [US5] Implement `getSupervisorMetrics` in `src/application/supervisor-metrics.ts` using `firstResolvedAt` for averages; null average when none resolved
- [ ] T055 [US5] Implement CSV export with server allowlist omitting `ServiceRequest.contactEmail` and `ServiceRequest.contactPhone` in `src/application/export-requests.ts` and `src/infrastructure/export/csv.ts`
- [ ] T056 [US5] Implement handlers in `app/api/v1/supervisor/metrics/route.ts` and `app/api/v1/supervisor/exports/requests/route.ts`
- [ ] T057 [US5] Build supervisor dashboard + export UI in `app/(staff)/supervisor/page.tsx`

**Checkpoint**: Supervisor demo (SC-005)

---

## Phase 8: User Story 6 — Staff flag possible duplicate requests (Priority: P3)

**Goal**: Flag request as possible duplicate of a primary; both remain independent

**Independent Test**: Flag B→A; both open independently; relationship staff-visible only (spec US6)

### Tests for User Story 6

- [ ] T058 [P] [US6] Contract test POST possible-duplicate in `tests/contract/possible-duplicate.test.ts`
- [ ] T059 [P] [US6] Integration test independence of statuses after flag/resolve in `tests/integration/possible-duplicate.test.ts` (FR-016)

### Implementation for User Story 6

- [ ] T060 [US6] Implement `flagPossibleDuplicate` in `src/application/flag-possible-duplicate.ts` citing `ServiceRequest.possibleDuplicateOfId` (no merge)
- [ ] T061 [US6] Implement handler in `app/api/v1/staff/requests/[id]/possible-duplicate/route.ts`
- [ ] T062 [US6] Add possible-duplicate controls on `app/(staff)/requests/[id]/page.tsx`

**Checkpoint**: BR-11 demoable

---

## Phase 9: User Story 7 — Resident notified on resolution (Priority: P3)

**Goal**: On resolve with contact, record demonstrable notification preview; no real send; resolve still works if notifier fails

**Independent Test**: Resolve with email → preview record; resolve without contact → no notify required; forced notifier failure → still Resolved (spec US7, FR-005)

### Tests for User Story 7

- [ ] T063 [P] [US7] Unit/integration tests for notification recorder success and failure isolation in `tests/unit/notification-recorder.test.ts` and `tests/integration/notification-preview.test.ts` (FR-017, FR-005)

### Implementation for User Story 7

- [ ] T064 [US7] Implement `NotificationRecorder` in `src/infrastructure/notifications/preview-recorder.ts` persisting `NotificationRecord` fields per data-model.md
- [ ] T065 [US7] Wire recorder into `src/application/resolve-request.ts` without failing the resolve transaction on recorder errors
- [ ] T066 [US7] Surface notification preview on staff resolve response / `app/(staff)/requests/[id]/page.tsx`

**Checkpoint**: BR-12 demo without real messaging

---

## Phase 10: Polish & Cross-Cutting Concerns

**Purpose**: E2E/a11y, cleanup docs, seed polish, quickstart validation

- [ ] T067 [P] Add Playwright e2e journeys for submit, lookup, triage, resolve, metrics, conflict in `tests/e2e/lifecycle.spec.ts` (SC-001–SC-007, SC-009)
- [ ] T068 [P] Add Playwright axe checks on submit, status, staff request, supervisor pages in `tests/e2e/a11y.spec.ts` (FR-020, SC-008)
- [ ] T069 [P] Write pilot cleanup runbook in `docs/pilot-cleanup.md` (FR-024)
- [ ] T070 Verify seed data covers ≥10 requests across departments/statuses in `prisma/seed.ts`
- [ ] T071 Run full `specs/001-service-request-mgmt/quickstart.md` validation checklist and fix gaps
- [ ] T072 [P] Add GitHub Actions CI workflow running lint + Vitest + Playwright on PR in `.github/workflows/ci.yml`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 Setup** → no deps
- **Phase 2 Foundational** → after Setup; **blocks all stories**
- **US1–US7** → after Foundational; prefer P1 order for MVP, then P2/P3
- **Polish** → after desired stories (minimum after US1–US4 for core demo)

### User Story Dependencies

| Story | Depends on | Notes |
|-------|------------|-------|
| US1 Submit | Foundation | MVP alone |
| US2 Lookup | Foundation (+ sample/US1 data) | Independently testable with seeded row |
| US3 Triage | Foundation | Needs requests (seed or US1) |
| US4 Progress/Resolve | Foundation; benefits from US3 assign | Can seed Assigned requests |
| US5 Supervisor | Foundation; richer with US3/US4 data | Seed sufficient for metrics |
| US6 Duplicates | Foundation; staff detail UI from US3/US4 | Can extend staff page |
| US7 Notify | US4 resolve path | Extends resolve use case |

### Within Each Story

Tests (fail first) → DTOs/domain usage → application → API → UI

### Parallel Opportunities

- Phase 1: T003–T006 in parallel after T002
- Phase 2: T009–T012, T014–T016, T018 in parallel after schema/client exist
- Per story: contract + integration tests marked [P] in parallel
- After Foundation: US1 and US2 can proceed in parallel; US5 can start with seed data while US4 finishes UI polish

---

## Parallel Example: User Story 1

```bash
# After Foundation, launch US1 tests together:
Task: T019 Contract test POST /api/v1/requests in tests/contract/submit-request.test.ts
Task: T020 Integration test submit in tests/integration/submit-request.test.ts

# Then implement sequentially T021 → T026
```

## Parallel Example: User Story 3

```bash
Task: T033 Contract tests staff triage in tests/contract/staff-triage.test.ts
Task: T034 Integration tests staff triage in tests/integration/staff-triage.test.ts
```

---

## Implementation Strategy

### MVP First (US1 only)

1. Phase 1 Setup  
2. Phase 2 Foundational  
3. Phase 3 US1  
4. **STOP** — validate submit + reference (SC-001)  

### Core Demo Slice (recommended before client demo)

1. MVP path above  
2. US2 lookup → US3 triage → US4 resolve  
3. Validate quickstart scenarios 1–4, 6–7  

### Full POC

1. Add US5 supervisor → US6 duplicates → US7 notification preview  
2. Polish e2e/a11y/CI/cleanup  

### Parallel Team Strategy

1. Team finishes Setup + Foundational together  
2. Dev A: US1+US2; Dev B: US3+US4; Dev C: US5 (seed-based) then US6/US7  

---

## Notes

- Cite FR/BR IDs in test titles for constitution VII traceability  
- Never put secrets in git; use `.env.example` only  
- Staff mutations always require `version`; conflicts return 409 with refresh message  
- Exports must not include email/phone columns  
- Commit after each task or logical group  
- Suggested MVP scope: **User Story 1** (submit); suggested client demo: **US1–US4**
