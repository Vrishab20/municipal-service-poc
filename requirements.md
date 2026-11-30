# Municipal Service Request Management System

**Prepared by:** Municipal Service Operations (fictional client)  
**Audience:** IT project team  
**Version:** 0.1 – Initial business requirements  
**Purpose:** Proof of concept using fictional municipal and resident data

## Background

Our team currently receives reports of public service issues by phone and email. Staff record requests in shared spreadsheets and forward them to the appropriate departments. This makes it difficult to see who is responsible for a request, whether work has started, and which requests have been outstanding for a long time.

We would like a single, easy-to-use application where residents can report issues and staff can manage those requests from submission through resolution.

## Business objectives

- Make it easier for residents to report non-emergency municipal issues and check their progress.
- Give staff a reliable view of outstanding requests and their assigned departments.
- Reduce manual follow-ups and improve accountability.
- Provide supervisors with an overview of workload and resolution performance.

## Who will use the system?

| User | What they need to do |
| --- | --- |
| Resident | Submit a service request and check its progress. |
| Service desk staff | Review incoming requests, assign them to a department and set their priority. |
| Department staff | View requests assigned to their department and update progress. |
| Supervisor | Monitor requests across departments and review performance. |

## Business requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| BR-01 | Residents must be able to submit a request with an issue category, description and location. They should be able to provide contact details where appropriate. | Must have |
| BR-02 | The system must provide a unique reference number and confirmation after a request is successfully submitted. | Must have |
| BR-03 | Residents must be able to check the current status of their request using their reference number. They must not see internal staff notes or other residents' personal information. | Must have |
| BR-04 | Staff must be able to view incoming requests and search or filter by reference number, category, status, priority and department. | Must have |
| BR-05 | Service desk staff must be able to assign or reassign a request to the appropriate department. | Must have |
| BR-06 | Staff must be able to classify requests as Low, Medium, High or Urgent to help manage workload. | Must have |
| BR-07 | Authorized staff must be able to update the request status as work progresses. Staff should be able to record a resolution summary when closing a request. | Must have |
| BR-08 | Staff must be able to leave internal notes on requests. | Must have |
| BR-09 | The system must keep a history of significant changes, including status, priority and department assignment, with the date and person responsible. | Must have |
| BR-10 | Supervisors must be able to view total open requests, breakdowns by status and department, and average resolution time. | Must have |
| BR-11 | Staff should be able to identify requests that may relate to the same issue, to avoid unnecessary duplicate work. | Should have |
| BR-12 | Residents should receive an update when their request is resolved. | Should have |
| BR-13 | Supervisors should be able to export a filtered list of requests for reporting purposes. | Should have |

## Expected service request workflow

1. A resident submits a request.
2. The service desk reviews the request, determines its priority and assigns it to a department.
3. Department staff begin work and record progress.
4. Once the issue is addressed, authorized staff resolve the request and record what was done.
5. The resident can check that the request has been resolved, and supervisors can review the completed work.

The main statuses we expect are **Submitted**, **Assigned**, **In Progress** and **Resolved**. Occasionally a request may need to be returned to another department or reopened after resolution.

## Example categories

| Category | Typical responsible department |
| --- | --- |
| Pothole or road damage | Roads and Maintenance |
| Broken streetlight | Traffic and Lighting |
| Missed garbage collection | Waste Services |
| Graffiti in a public space | Public Works |
| Damaged park equipment | Parks and Recreation |

These examples are illustrative. Staff may need additional categories or different routing depending on the issue.

## Example scenarios

- A resident reports a pothole near a school. Service desk staff assign it to Roads and Maintenance, prioritize it and monitor its progress. The resident checks the reference number and sees that the request has been resolved.
- Two residents report what appears to be the same broken streetlight. Staff need a way to recognize the possible duplication without losing either report.
- A request lands with the wrong department. Staff reassign it while retaining the original submission and change history.
- A supervisor wants to see which departments have the most outstanding requests and whether resolution times are improving.

## General expectations

- The application should be straightforward for residents and non-technical staff, including people using mobile devices or assistive technologies.
- Personal information should be limited to what is necessary and protected from unauthorized access.
- Staff functions should only be available to authorized users, with access appropriate to their responsibilities.
- The application should provide clear feedback when information is missing or an action cannot be completed.
- The team should be able to demonstrate the application with a small set of realistic, fictional sample requests.
- We want a solution that can be maintained and extended if the pilot is successful.

## Scope of the proof of concept

The initial demonstration should cover the complete lifecycle of a non-emergency service request, staff assignment and status updates, resident status lookup, and basic supervisor reporting.

Live municipal systems, real resident records, emergency dispatch, payments, GIS integrations, and production deployment are outside the scope of this pilot. Any notifications may be demonstrated without sending messages to real residents.

## What we expect to see in the demonstration

- A resident can submit a valid service request and receive a reference number.
- Staff can find, prioritize and assign the request.
- Department staff can update its status and document a resolution.
- The reference number allows the resident to see the current public-facing status without exposing internal or private information.
- A supervisor can view updated request counts and activity.
- The system retains a history of request changes and prevents inappropriate access to staff-only functions.

We would like the IT team to review these requirements with us before development begins. We are open to recommendations on how to meet the business needs and are not prescribing a particular technical solution at this stage.
