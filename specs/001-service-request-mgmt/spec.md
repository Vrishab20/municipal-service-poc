# Feature Specification: Municipal Service Request Management

**Feature Branch**: `001-service-request-mgmt`

**Created**: 2026-11-29

**Status**: Clarified (ready for planning) — 2026-11-29

**Input**: User description: "Review requirements.md (client initial business requirements). Generate a functional specification based on these requirements and the established constitution. Preserve traceability to the original business requirements. Identify ambiguities without inventing business decisions. Do not select technologies or begin implementation."

**Source**: `requirements.md` (v0.1 – Initial business requirements)  
**Governance**: `.specify/memory/constitution.md` (v1.0.0)

### Clarification decisions (2026-11-29)

| Topic | Choice | Decision |
| --- | --- | --- |
| Q1 Contact fields | A | Email and phone are optional; none required to submit |
| Q2 Lifecycle & roles | A | Reassign any time before Resolved; reopen Resolved → In Progress; service desk + supervisor reassign/reopen/priority; department staff progress/resolve for their department only |
| Q3 Related requests | B | Staff flag a request as “possible duplicate of” a primary request; both remain independent and open until each is resolved |

## Clarifications

### Session 2026-11-29

- Q: When a resident looks up a request by reference number, what information should they be allowed to see? → A: Option B — status, category, public-facing location, last updated date/time, and a short public resolution outcome when Resolved; never internal notes, staff names, personal information, or full change history. Public location must not disclose a private residential address or other sensitive location detail. Public resolution outcome is a separate field from internal notes so staff control what residents see.
- Q: Must staff provide both an internal resolution summary and a public resolution outcome before a request can be marked Resolved? → A: Option B — public resolution outcome mandatory; internal resolution summary optional. Public outcome must clearly state how the issue was addressed without exposing sensitive information.
- Q: When a supervisor exports a filtered list of requests, should optional resident contact details (email/phone) be included by default? → A: Option B — always exclude resident email and phone from POC exports; operational reporting only. Controlled contact-inclusive export deferred to a future change request if needed.
- Q: If two staff members change the same request at nearly the same time, how should the system behave? → A: Option B — if the request changed since it was opened, block save with a clear conflict message; staff must refresh and review before retrying; preserve previously saved changes; record only successful updates in history.
- Q: How long should the POC keep service requests, notes, and resident contact details? → A: Option A — retain for pilot duration; at pilot end delete or anonymize all retained data including exports and backups; may keep anonymized aggregate statistics for POC evaluation; document cleanup; fictional data only; formal municipal retention policy deferred until before production.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Resident submits a service request (Priority: P1)

A resident reports a non-emergency municipal issue by providing a category, description, and location, and may include contact details when they choose to. On successful submission, they receive a unique reference number and confirmation they can use later.

**Why this priority**: Intake is the entry point for all other value; without submission there is nothing to manage or track.

**Independent Test**: Submit a complete request with sample data and verify a unique reference and confirmation are returned; reject incomplete required fields with clear feedback.

**Acceptance Scenarios**:

1. **Given** the resident is on the request submission experience, **When** they provide category, description, and location and submit, **Then** the system accepts the request, assigns a unique reference number, and shows confirmation including that reference (BR-01, BR-02).
2. **Given** the resident omits a required field (category, description, or location), **When** they attempt to submit, **Then** the system does not create a request and explains what is missing in plain language.
3. **Given** the resident optionally provides contact details, **When** submission succeeds, **Then** those details are stored with the request for staff use and are not exposed through public status lookup (BR-01, BR-03).

---

### User Story 2 - Resident checks request progress (Priority: P1)

A resident uses their reference number to see the current public-facing status of their request, without seeing internal staff notes or other residents’ personal information.

**Why this priority**: Progress visibility is an explicit business objective and a Must-have requirement; it closes the resident loop without requiring staff callbacks.

**Independent Test**: Look up a known reference and confirm only public status information is shown; attempt lookup of another resident’s data via guesses or enumeration safeguards as defined for the POC.

**Acceptance Scenarios**:

1. **Given** a valid reference for an existing request, **When** the resident looks it up, **Then** they see current status, issue category, public-facing location, and last updated date/time (BR-03).
2. **Given** a valid reference for a Resolved request with a public resolution outcome, **When** the resident looks it up, **Then** they also see that short public resolution outcome and do not see internal notes, staff names, contact PII, or full change history (BR-03).
3. **Given** a valid reference, **When** the resident views status, **Then** internal notes, staff names, other residents’ personal information, and full change history are not visible (BR-03).
4. **Given** an unrecognized or malformed reference, **When** the resident looks it up, **Then** the system indicates the request was not found without revealing whether similar references exist beyond a generic failure message.

---

### User Story 3 - Service desk triages and assigns requests (Priority: P1)

Service desk staff review incoming requests, set priority (Low, Medium, High, Urgent), and assign or reassign each request to the appropriate department while retaining submission content and change history.

**Why this priority**: Assignment and priority are Must-have and unblock department work; accountability depends on a clear owner department.

**Independent Test**: As service desk staff, find an unassigned Submitted request, set priority, assign a department, and confirm status moves to Assigned and history records the change.

**Acceptance Scenarios**:

1. **Given** authorized service desk staff and a Submitted request, **When** they assign a department and set a priority, **Then** the request reflects the new department and priority, status becomes Assigned, and the change is recorded in history with date and actor (BR-05, BR-06, BR-09).
2. **Given** a request assigned to the wrong department, **When** staff reassign it, **Then** the new department is reflected, original submission content remains intact, and the reassignment appears in history (BR-05, BR-09).
3. **Given** staff need to find work, **When** they search or filter by reference, category, status, priority, and/or department, **Then** matching requests are listed (BR-04).

---

### User Story 4 - Department staff update progress and resolve (Priority: P1)

Department staff view requests for their department, update status as work progresses, add internal notes, and record a resolution summary when closing a request. Authorized staff perform status updates consistent with the agreed lifecycle.

**Why this priority**: Resolution and progress updates are Must-have for the end-to-end lifecycle demonstration.

**Independent Test**: As department staff, open an Assigned request for their department, move it to In Progress, add a note, then resolve with a resolution summary; confirm resident-visible status updates and notes stay internal.

**Acceptance Scenarios**:

1. **Given** a request Assigned to a department, **When** authorized staff mark it In Progress, **Then** status updates and the change is recorded in history (BR-07, BR-09).
2. **Given** a request In Progress and a non-empty public resolution outcome that does not expose sensitive information, **When** authorized staff mark it Resolved (with or without an optional internal resolution summary), **Then** status becomes Resolved, history records the closure, and only the public outcome is resident-visible (BR-07, BR-09).
3. **Given** a request In Progress, **When** authorized staff attempt to resolve without a public resolution outcome, **Then** the system rejects the action and explains that a public resolution outcome is required.
4. **Given** staff working a request, **When** they add an internal note, **Then** the note is visible to authorized staff and not to residents via status lookup (BR-08, BR-03).

---

### User Story 5 - Supervisor monitors workload and performance (Priority: P2)

Supervisors view totals of open requests, breakdowns by status and department, and average resolution time, and may export a filtered list for reporting.

**Why this priority**: Supervisor overview is Must-have for accountability objectives; export is Should-have and can follow the core metrics view.

**Independent Test**: Seed sample requests across departments/statuses, open the supervisor overview, and verify counts and average resolution time match the sample; export a filtered list when export is in scope for the demo.

**Acceptance Scenarios**:

1. **Given** existing open and resolved requests, **When** a supervisor opens the overview, **Then** they see total open requests, breakdowns by status and by department, and average resolution time (BR-10).
2. **Given** a supervisor applies filters to a request list, **When** they export, **Then** they receive a filtered operational list that never includes resident email or phone numbers (BR-13).

---

### User Story 6 - Staff flag related or possible duplicate requests (Priority: P3)

Staff identify requests that may relate to the same underlying issue so duplicate field work can be avoided, without discarding either resident report.

**Why this priority**: Client priority is Should-have; valuable for the streetlight duplicate scenario but not required to demonstrate the core lifecycle.

**Independent Test**: Create two similar requests; flag the second as a possible duplicate of the first; confirm both remain independently open and the relationship is visible to authorized staff.

**Acceptance Scenarios**:

1. **Given** two requests that appear to describe the same issue, **When** authorized staff flag one as a possible duplicate of a chosen primary request, **Then** both reports remain available and independently actionable, and the possible-duplicate relationship is visible to authorized staff (BR-11).
2. **Given** a request flagged as a possible duplicate of a primary, **When** staff resolve either request, **Then** the other request’s status is unchanged unless staff update it separately.

---

### User Story 7 - Resident notified on resolution (Priority: P3)

When a request is resolved, the resident receives an update. For the POC, notifications may be demonstrated without sending messages to real residents.

**Why this priority**: Should-have; core demo can show resolution via status lookup even if outbound notification is simulated.

**Acceptance Scenarios**:

1. **Given** a request is resolved and optional contact details were provided, **When** resolution completes, **Then** a resident-facing resolution update is produced in a demonstrable form that does not require messaging real people (BR-12; POC scope).
2. **Given** a request is resolved and no contact details were provided, **When** resolution completes, **Then** the request still resolves successfully and no outbound resident update is required; the resident can still learn the outcome via reference lookup.

---

### Edge Cases

- Submission with missing required fields (category, description, location).
- Lookup with invalid, expired, or unknown reference numbers.
- Reassignment after work has already started (In Progress).
- Attempt to use resident-facing paths to reach staff-only functions (notes, assignment, metrics, export).
- Department staff attempting to act on requests not assigned to their department (must be denied).
- Attempt to resolve without a public resolution outcome (must be rejected).
- Resolve with public outcome only and no internal resolution summary (allowed).
- Concurrent updates: second saver blocked with conflict message if request changed since open; must refresh and retry; prior successful save preserved; only successful updates enter history.
- Possible-duplicate flagging when one request is already Resolved (relationship still allowed; each request keeps its own status).
- Notification path when contact details were not provided (resolve succeeds; no outbound update).
- Reopen of a Resolved request by service desk or supervisor (status returns to In Progress).
- Supervisor metrics when there are zero resolved requests (average resolution time undefined/empty state).

## Requirements *(mandatory)*

### Functional Requirements

#### Resident intake and tracking

- **FR-001**: Residents MUST be able to submit a non-emergency service request that includes issue category, description, and location. Email and phone contact details are optional; neither is required to submit. The location captured for public display MUST be suitable as a **public-facing location** and MUST NOT disclose a resident’s private residential address or other sensitive location detail. *(BR-01; Clarification Q1:A; Session 2026-11-29)*
- **FR-002**: On successful submission, the system MUST issue a unique reference number and present confirmation that includes that reference. *(BR-02)*
- **FR-003**: Residents MUST be able to retrieve request progress using the reference number. The resident-visible payload MUST be limited to: current status, issue category, public-facing location, last updated date/time, and—when status is Resolved—a short **public resolution outcome**. *(BR-03; Session 2026-11-29)*
- **FR-004**: Resident status views MUST NOT expose internal staff notes, staff names, personal information (including contact details), full change history, or any internal resolution summary that is distinct from the public resolution outcome. *(BR-03; Session 2026-11-29)*
- **FR-005**: Request submission and status lookup MUST remain usable when non-critical capabilities (for example notifications or analytics) are unavailable, with clear feedback if an action cannot be completed. *(Constitution: resilience of essential paths; General expectations)*

#### Staff work management

- **FR-006**: Authorized staff MUST be able to view incoming and existing requests and search or filter by reference number, category, status, priority, and department. *(BR-04)*
- **FR-007**: Service desk staff MUST be able to assign and reassign a request to a department. *(BR-05)*
- **FR-008**: Authorized staff MUST be able to classify a request as Low, Medium, High, or Urgent. *(BR-06)*
- **FR-009**: Authorized staff MUST be able to update request status through the POC lifecycle statuses Submitted, Assigned, In Progress, and Resolved, subject to these rules *(BR-07; Expected workflow; Clarification Q2:A)*:
  - **Happy path**: Submitted → Assigned (on department assignment) → In Progress → Resolved.
  - **Reassign / return**: Service desk or supervisor MAY change department any time before Resolved. If the request was In Progress, status MAY remain In Progress or return to Assigned when reassigned (actor chooses as part of the reassignment action); history MUST record department and status changes.
  - **Reopen**: Service desk or supervisor MAY reopen a Resolved request, moving it to In Progress; history MUST record the reopen.
  - **Department staff**: MAY move requests assigned to their department from Assigned → In Progress and In Progress → Resolved (with resolution summary). They MUST NOT reassign department, reopen Resolved requests, or update requests for other departments.
  - **Priority**: Service desk and supervisor MAY set or change priority any time before Resolved.
- **FR-010**: When a request is closed as Resolved, authorized staff MUST provide a **public resolution outcome** (resident-visible, mandatory). An **internal resolution summary** (staff-only) MAY be provided and is optional. The public outcome MUST clearly communicate how the issue was addressed without exposing sensitive information, MUST be editable independently of internal notes, and MUST NOT be substituted by internal notes. Resolving without a public resolution outcome MUST be rejected with clear feedback. *(BR-07; Session 2026-11-29)*
- **FR-011**: Authorized staff MUST be able to leave internal notes on a request that are visible to authorized staff only and MUST NOT be used as the resident-facing resolution outcome. *(BR-08; Session 2026-11-29)*

#### Accountability and history

- **FR-012**: The system MUST retain a history of significant changes including at least status, priority, and department assignment, each with date/time and the person (or actor) responsible. History MUST be immutable for audit purposes (append-only from a business perspective) and MUST record only successful updates. *(BR-09; Constitution: public accountability; Session 2026-11-29)*
- **FR-013**: Original submission content MUST remain available after reassignment or other triage changes. *(Example scenarios; BR-05)*
- **FR-023**: When authorized staff attempt to save changes to a request that has been modified since they loaded it, the system MUST reject the stale save, display a clear conflict message, and require the staff member to refresh and review the latest information before retrying. Previously saved successful changes MUST be preserved. *(Session 2026-11-29)*

#### Supervisor insight

- **FR-014**: Supervisors MUST be able to view total open requests, breakdowns by status, breakdowns by department, and average resolution time. *(BR-10)*
- **FR-015**: Supervisors SHOULD be able to export a filtered list of requests for operational reporting. Exports MUST NEVER include resident email addresses or phone numbers in this POC. Controlled contact-inclusive export is out of scope and requires a future change request. *(BR-13; Constitution: privacy; Session 2026-11-29)*

#### Related requests and notifications

- **FR-016**: Authorized staff SHOULD be able to flag a request as a **possible duplicate of** a designated primary request. Both requests MUST remain independent records (no merge/discard); each keeps its own status, notes, and resolution. The relationship MUST be visible to authorized staff and MUST NOT appear on resident status views. *(BR-11; Clarification Q3:B)*
- **FR-017**: When a request is resolved and optional contact details were provided, the resident SHOULD receive a resolution update. If no contact details exist, resolution still succeeds and no outbound update is required. For this POC, updates MAY be demonstrated without sending messages to real residents. *(BR-12; POC scope; Clarification Q1:A)*

#### Access control, privacy, and accessibility

- **FR-018**: Staff-only capabilities MUST be available only to authorized users. Resident and staff capabilities MUST remain distinct. Role capabilities for the POC *(Clarification Q2:A)*:

  | Capability | Resident | Service desk | Department staff | Supervisor |
  | --- | --- | --- | --- | --- |
  | Submit request / lookup by reference | Yes | — | — | — |
  | Search/filter all requests | No | Yes | Own department only | Yes |
  | Assign / reassign department | No | Yes | No | Yes |
  | Set / change priority | No | Yes | No | Yes |
  | Assigned → In Progress / resolve | No | No* | Own department only | Yes |
  | Reopen Resolved → In Progress | No | Yes | No | Yes |
  | Internal notes | No | Yes | Own department only | Yes |
  | Possible-duplicate flag | No | Yes | Own department only | Yes |
  | Supervisor metrics / export | No | No | No | Yes |

  \*Service desk focuses on triage; supervisors may perform progress/resolve for oversight in the POC. *(General expectations; Constitution: role separation, security)*
- **FR-019**: The system MUST collect and expose only personal data needed for documented purposes; resident PII MUST NOT appear in unauthorized views, public status responses, or unconstrained exports. *(General expectations; Constitution: privacy)*
- **FR-020**: Resident and staff interactive flows in scope (submit, status lookup, triage, progress update, supervisor overview) MUST be operable by people using mobile devices and assistive technologies, meeting WCAG 2.2 Level AA for in-scope interfaces. Status and priority MUST NOT be conveyed by color alone. *(General expectations; Constitution: accessibility)*
- **FR-021**: The system MUST provide clear feedback when information is missing or an action cannot be completed. *(General expectations)*
- **FR-022**: The POC MUST be demonstrable with a small set of realistic fictional sample requests and MUST NOT depend on live municipal systems, real resident records, emergency dispatch, payments, GIS integrations, or production deployment. *(POC scope)*
- **FR-024**: The POC MUST retain service requests, internal notes, change history, and contact details for the duration of the pilot only. At pilot end, all retained data—including generated exports and backups—MUST be deleted or anonymized; anonymized aggregate statistics MAY be kept for POC evaluation; the cleanup process MUST be documented. A formal municipal retention schedule is out of scope until before any production deployment. *(Constitution: privacy; Session 2026-11-29)*

### Requirements Traceability

| Business ID | Priority | Functional requirements |
| --- | --- | --- |
| BR-01 | Must have | FR-001 |
| BR-02 | Must have | FR-002 |
| BR-03 | Must have | FR-003, FR-004 |
| BR-04 | Must have | FR-006 |
| BR-05 | Must have | FR-007, FR-013 |
| BR-06 | Must have | FR-008 |
| BR-07 | Must have | FR-009, FR-010 |
| BR-08 | Must have | FR-011 |
| BR-09 | Must have | FR-012 |
| BR-10 | Must have | FR-014 |
| BR-11 | Should have | FR-016 |
| BR-12 | Should have | FR-017 |
| BR-13 | Should have | FR-015 |
| Constitution / general expectations | — | FR-005, FR-018, FR-019, FR-020, FR-021, FR-022 |

### Key Entities

- **Service Request**: A resident-reported non-emergency issue; includes reference number, category, description, public-facing location, optional contact details, priority, status, assigned department, internal resolution summary, public resolution outcome (when resolved), and timestamps for submission and last significant update.
- **Public Resolution Outcome**: Short resident-visible statement of how the issue was resolved; separate from internal notes and from the internal resolution summary.
- **Public-Facing Location**: Location text or description safe for resident status display; must not be a private residential address or other sensitive location detail.
- **Category**: A classification of issue type (examples: pothole, streetlight, missed collection, graffiti, park equipment). Illustrative list only; staff may need additional categories later without changing core lifecycle behavior.
- **Department**: Organizational owner that performs or coordinates field work (examples: Roads and Maintenance, Traffic and Lighting, Waste Services, Public Works, Parks and Recreation).
- **Priority**: Work-management classification: Low, Medium, High, Urgent.
- **Status**: Lifecycle state: Submitted, Assigned, In Progress, Resolved, with reassign-before-Resolved and reopen Resolved → In Progress per FR-009.
- **Internal Note**: Staff-only commentary attached to a request; never shown on resident status views.
- **Change History Entry**: Record of a significant change (at least status, priority, department assignment) with when and who.
- **Possible Duplicate Relationship** *(Should-have)*: Flag from a request to a designated primary request indicating possible duplication; both requests remain independent (FR-016).
- **User Role**: Resident, Service desk staff, Department staff, Supervisor—capabilities as in FR-018.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A resident can submit a valid service request and receive a unique reference number in a single uninterrupted attempt under 3 minutes in a facilitated demo.
- **SC-002**: Using only the reference number, a resident can see status, category, public-facing location, last updated time, and (when Resolved) the public resolution outcome in under 1 minute, without seeing internal notes, staff names, contact PII, or full change history.
- **SC-003**: Service desk staff can locate a Submitted request, set priority, and assign a department so the request appears Assigned to that department, with the change visible in history, in under 3 minutes.
- **SC-004**: Department staff can move a request from Assigned through In Progress to Resolved with a required public resolution outcome (internal summary optional), and the resident-facing view shows Resolved plus that public outcome.
- **SC-005**: For a prepared sample set of at least 10 fictional requests across multiple departments and statuses, supervisor overview figures for open count, status breakdown, department breakdown, and average resolution time match the sample within the same demo session after updates are made.
- **SC-006**: 100% of attempted accesses to staff-only actions through resident-facing entry points are denied in verification scenarios for the demo.
- **SC-007**: Every status, priority, and department-assignment change performed in the demo appears in request history with date/time and responsible actor.
- **SC-008**: Primary resident and staff keyboard-only paths for submit, lookup, assign, and resolve are completable without requiring a pointer device (constitution accessibility bar for in-scope flows).
- **SC-009**: When two staff update paths conflict on one request, the later stale save is rejected with a conflict message, the earlier successful save remains, and history contains only the successful update.

## Assumptions

- Scope is a non-emergency municipal service-request POC using fictional municipal and resident data only.
- Phone/email intake continues outside this application for the pilot; the POC application focuses on direct resident submission plus staff management (channel-neutral domain rules remain a design constraint for later channels).
- Example categories and departments in `requirements.md` are illustrative starter values for the demo, not an exhaustive catalog.
- “Should have” items (possible-duplicate flagging, resolution notification, export) remain in POC scope; Must-have lifecycle items define the minimum demonstrable slice.
- Average resolution time for BR-10 is elapsed time from submission timestamp to Resolved timestamp; reopen after Resolved starts a new open period that is excluded from the original resolution interval used in the average (resolved duration is measured on the first Resolved completion unless supervisors redefine later).
- Notifications for BR-12 in the POC are demonstrable (for example, a visible “notification recorded” preview) without delivering messages to real people, and only when optional contact details exist.
- Residents rely on reference-number knowledge for lookup in the POC (no resident account required).
- Categories in the POC are fixed sample values sufficient for the demo.
- Intake “location” is treated as public-facing location for display; staff may correct it if a submission would otherwise expose sensitive private-address detail.
- All pilot data is fictional; no real resident records are used.
- No technology stack, hosting model, or library choices are implied by this specification.

## Out of Scope (POC)

- Live municipal system integrations
- Real resident records or production identity providers
- Emergency dispatch
- Payments
- GIS / map platform integrations
- Production deployment and operational SLAs beyond demo credibility
- Prescribing a particular technical solution
- Export of resident email or phone numbers (deferred beyond POC)
- Formal multi-year municipal data retention schedule (established before production, not during POC)

## Remaining Open Ambiguities

None blocking planning. Session 2026-11-29 clarified resident-visible payload, resolve-field rules, export PII exclusion, concurrent-edit conflicts, and pilot retention/cleanup.