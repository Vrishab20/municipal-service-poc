# Implementation Plan: Municipal Service Request Management

**Branch**: `001-service-request-mgmt` | **Date**: 2026-11-29 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-service-request-mgmt/spec.md`

## Summary

Build a POC web application where residents submit and track non-emergency municipal service requests by reference number, and authorized staff triage, update, resolve, relate possible duplicates, and supervise workload—with immutable history, privacy-filtered public views, optimistic concurrency, and constitution-aligned security, accessibility, and testability. Technical approach: TypeScript Next.js App Router app with layered domain/application modules, Prisma/SQLite persistence, Auth.js staff sessions, REST `/api/v1` contracts, and Vitest + Playwright (+ axe) coverage mapped to FR/BR IDs.

## Technical Context

**Language/Version**: TypeScript 5.x on Node.js 22 LTS

**Primary Dependencies**: Next.js (App Router), React, Auth.js (NextAuth Credentials), Prisma, Zod, Vitest, Playwright, axe-core

**Storage**: SQLite via Prisma (schema portable to PostgreSQL); file-backed pilot data

**Testing**: Vitest (unit/integration/contract), Playwright (e2e), axe checks on primary flows

**Target Platform**: Local web app for facilitated demo (desktop + mobile browsers); no production deploy in scope

**Project Type**: Full-stack web application (resident + staff UI, JSON API)

**Performance Goals**: Demo-scale responsiveness — submit/lookup/triage paths complete within success-criteria wall times (SC-001–SC-004); not a load-tested production SLA

**Constraints**: WCAG 2.2 AA for in-scope UI; staff authZ on every staff endpoint; public responses privacy-filtered; exports never include email/phone; optimistic concurrency on request mutations; no real resident data or live municipal integrations

**Scale/Scope**: ~10–100 fictional requests for demo; 4 staff roles; fixed sample categories/departments; Should-have features (duplicates, notification preview, CSV export) included

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Plan evidence |
|-----------|------|---------------|
| I. Security by Design | PASS | Staff Auth.js sessions; role checks in application services; Zod validation at boundaries; secrets in `.env` only; public vs staff route separation |
| II. Privacy & Data Minimization | PASS | Optional contact; public DTO allowlist (FR-003/004); export column allowlist excludes email/phone; pilot retention/cleanup (FR-024) documented in quickstart |
| III. Accessibility | PASS | Semantic UI, non-color status cues, Playwright+axe on P1 flows, keyboard journeys in quickstart |
| IV. Modular Architecture | PASS | `domain` / `application` / `infrastructure` / `ui` layout; handlers thin; channel-neutral lifecycle in domain |
| V. Maintainability | PASS | Domain naming (request, assignment, resolution); justified single-app complexity; cleanup runbook in quickstart |
| VI. Automated Testing | PASS | Vitest domain + API tests; Playwright e2e; FR IDs in test titles; CI expected to block on failure (tasks phase) |
| VII. Requirements Traceability | PASS | FR/BR referenced in plan, contracts, data-model, quickstart scenarios, and future tasks |
| Public accountability | PASS | Append-only `ChangeHistoryEntry` on successful status/priority/department changes |
| Role separation | PASS | FR-018 matrix enforced server-side; residents cannot call staff APIs |
| Resilience of essential paths | PASS | Notification recorder isolated; submit/lookup independent of notifier |
| Compliance readiness | PASS | Export/history shapes support later disclosure; pilot wipe documented |

**Post-Phase 1 re-check**: PASS — data-model includes version + history; OpenAPI separates public vs staff schemas; quickstart validates privacy, conflict, and cleanup.

## Project Structure

### Documentation (this feature)

```text
specs/001-service-request-mgmt/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── openapi.yaml
├── checklists/
│   └── requirements.md
└── tasks.md                 # Created by /speckit-tasks (not this command)
```

### Source Code (repository root)

```text
app/                          # Next.js App Router
├── (public)/                 # Resident submit + status lookup pages
├── (staff)/                  # Staff console (auth-gated)
│   ├── requests/
│   ├── supervisor/
│   └── login/
└── api/v1/                   # Route handlers → application services

src/
├── domain/                   # Status machine, authZ rules, reference ids, projections
├── application/              # Use cases: submit, lookup, triage, progress, metrics, export, notify
├── infrastructure/           # Prisma repos, Auth.js, notification recorder, CSV export
└── ui/                       # Shared accessible components (status badge with text, forms)

prisma/
├── schema.prisma
└── seed.ts                   # Fictional categories, departments, staff, sample requests

tests/
├── unit/                     # Domain rules (FR-009, FR-018, privacy projection)
├── integration/              # API + DB (incl. 409 conflicts, export columns)
├── contract/                 # OpenAPI response shape checks
└── e2e/                      # Playwright journeys + axe

docs/
└── pilot-cleanup.md          # FR-024 delete/anonymize procedure
```

**Structure Decision**: Single Next.js web application with layered `src/` modules (not a multi-repo split). Matches constitution modularity without multi-service ops cost for the POC.

## Complexity Tracking

> No constitution violations requiring justification.
