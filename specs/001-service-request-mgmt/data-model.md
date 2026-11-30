# Data Model: Municipal Service Request Management

**Feature**: `001-service-request-mgmt`  
**Date**: 2026-11-29  
**Source**: [spec.md](./spec.md) Key Entities + clarifications

## Enumerations

### RequestStatus
`SUBMITTED` | `ASSIGNED` | `IN_PROGRESS` | `RESOLVED`

### Priority
`LOW` | `MEDIUM` | `HIGH` | `URGENT`

### StaffRole
`SERVICE_DESK` | `DEPARTMENT_STAFF` | `SUPERVISOR`

### HistoryField
`STATUS` | `PRIORITY` | `DEPARTMENT` | `REOPEN` | `OTHER_SIGNIFICANT`

## Entities

### Category
| Field | Type | Rules |
|-------|------|-------|
| id | string (stable slug) | Required, unique |
| name | string | Required |
| defaultDepartmentId | string FK → Department | Optional hint for triage UI |

Seed examples: pothole, streetlight, missed-garbage, graffiti, park-equipment.

### Department
| Field | Type | Rules |
|-------|------|-------|
| id | string (stable slug) | Required, unique |
| name | string | Required |

Seed examples: roads-maintenance, traffic-lighting, waste-services, public-works, parks-recreation.

### StaffUser
| Field | Type | Rules |
|-------|------|-------|
| id | string | Required, unique |
| email | string | Required, unique (login) |
| displayName | string | Required |
| role | StaffRole | Required |
| departmentId | string FK? | Required when role = DEPARTMENT_STAFF; null otherwise |
| passwordHash | string | Required (infra only; never in API responses) |
| active | boolean | Default true |

### ServiceRequest
| Field | Type | Rules |
|-------|------|-------|
| id | string (uuid) | Required, unique |
| referenceNumber | string | Required, unique; format `MSR-YYYYMMDD-XXXX` |
| categoryId | string FK | Required |
| description | string | Required, non-empty, max length enforced at boundary |
| publicLocation | string | Required; public-facing; must not be private residential address (validated by guidance + staff correction) |
| contactEmail | string? | Optional; valid email if present |
| contactPhone | string? | Optional; basic phone format if present |
| priority | Priority? | Null while SUBMITTED until set; required to leave triage norms when assigning (set on assign) |
| status | RequestStatus | Required; default SUBMITTED |
| departmentId | string FK? | Null until Assigned |
| publicResolutionOutcome | string? | Required when transitioning to RESOLVED; resident-visible |
| internalResolutionSummary | string? | Optional; staff-only |
| possibleDuplicateOfId | string FK? → ServiceRequest | Optional; self-relation; must not equal id |
| version | int | Required; default 0; increment on every successful mutating save |
| submittedAt | datetime | Required; set on create |
| updatedAt | datetime | Required; bump on successful mutation |
| firstResolvedAt | datetime? | Set on first transition to RESOLVED; not cleared on reopen (metrics) |
| resolvedAt | datetime? | Current resolution timestamp; cleared on reopen |

**Relationships**:
- belongs to Category, optional Department
- optional possibleDuplicateOf → another ServiceRequest (primary)
- has many InternalNote, ChangeHistoryEntry, NotificationRecord

### InternalNote
| Field | Type | Rules |
|-------|------|-------|
| id | string | Required |
| requestId | string FK | Required |
| authorStaffUserId | string FK | Required |
| body | string | Required, non-empty |
| createdAt | datetime | Required |

Never included in public projections.

### ChangeHistoryEntry
| Field | Type | Rules |
|-------|------|-------|
| id | string | Required |
| requestId | string FK | Required |
| field | HistoryField | Required |
| fromValue | string? | Prior value serialized |
| toValue | string? | New value serialized |
| actorStaffUserId | string FK? | Null only for system/resident-originated create markers if used |
| createdAt | datetime | Required |

**Rules**: Append-only; written only after successful mutation (FR-012, FR-023). Resident create may log initial SUBMITTED with null staff actor or a system actor.

### NotificationRecord
| Field | Type | Rules |
|-------|------|-------|
| id | string | Required |
| requestId | string FK | Required |
| channel | string | e.g. `PREVIEW_EMAIL` |
| recipientHint | string | Masked/redacted contact hint for staff demo (not full dump in lists) |
| bodyPreview | string | Demonstrable message content |
| createdAt | datetime | Required |
| delivered | boolean | Always false for POC real delivery; preview only |

## State transitions (ServiceRequest.status)

```text
SUBMITTED --> ASSIGNED        (assign department + priority; SERVICE_DESK or SUPERVISOR)
ASSIGNED --> IN_PROGRESS      (DEPARTMENT_STAFF of owning dept, or SUPERVISOR)
IN_PROGRESS --> RESOLVED      (same; requires publicResolutionOutcome)
RESOLVED --> IN_PROGRESS      (reopen; SERVICE_DESK or SUPERVISOR; clear resolvedAt)

Department reassignment (before RESOLVED): SERVICE_DESK or SUPERVISOR
  - may keep IN_PROGRESS or set ASSIGNED (actor choice)
Priority change (before RESOLVED): SERVICE_DESK or SUPERVISOR
```

Illegal transitions MUST be rejected with clear errors (FR-021).

## Authorization overlay

| Action | SERVICE_DESK | DEPARTMENT_STAFF | SUPERVISOR |
|--------|--------------|------------------|------------|
| List/filter all | Yes | Own department only | Yes |
| Assign/reassign/priority | Yes | No | Yes |
| Progress/resolve | No | Own department | Yes |
| Reopen | Yes | No | Yes |
| Notes / duplicate flag | Yes | Own department | Yes |
| Metrics / export | No | No | Yes |

Residents: create + public get by reference only.

## Public projection (resident lookup)

Allowlist only: `referenceNumber`, `status`, `categoryName`, `publicLocation`, `updatedAt`, `publicResolutionOutcome` (when RESOLVED).

Exclude: contact fields, notes, history, staff names, internalResolutionSummary, department internal ids if sensitive, version (optional to omit), possibleDuplicateOf.

## Validation summary

- Create: categoryId, description, publicLocation required; email/phone optional with format checks.
- Assign: departmentId + priority required; status → ASSIGNED.
- Resolve: publicResolutionOutcome required non-empty; internalResolutionSummary optional.
- Mutating staff APIs: `version` required; mismatch → conflict, no history row.
- Export rows: never select contactEmail/contactPhone.

## Retention (FR-024)

Pilot retains all rows for duration. At end: delete SQLite file, local exports, and backups; optional anonymized aggregate stats file may remain; see `docs/pilot-cleanup.md` / quickstart.
