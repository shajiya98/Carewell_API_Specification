
# API Specification for Jira Story: CW-2

**Engineering Manager Approval:** Pending

---

## API Specification

# CareWell Health: Appointment Status API Specification

**Source Jira Story:** CW-2  
**Specification Status:** Draft  
**Engineering Manager Approval:** Pending

## API Overview
Allows patients to retrieve their own appointment status.

## Endpoint
**Method:** GET  
**Path:** /api/appointments/{id}/status

## Path Parameters
- id: Appointment identifier
- Data type: Pending clarification

## Response Fields
- id: Appointment identifier
- status: Appointment status
- doctor: Assigned doctor, displayed for confirmed appointments
- room: Assigned room, displayed for confirmed appointments

## Error Response
Fields:
- code
- message

Known error:
- HTTP 404: APPOINTMENT_NOT_FOUND

## Security Requirements
- Patients can access only their own appointments.
- Appointment ownership must be validated on the server side.
- Unauthorized access must not disclose another patient's appointment information.

## Missing Technical Information
- Authentication mechanism
- Parameter and response-field data types
- Complete response schema
- Additional HTTP status codes and error formats

## Review
**Reviewer:** Engineering Manager  
**Approval Status:** Pending Engineering Manager Approval

This specification is a draft based on confirmed CareWell requirements. Missing technical details require clarification before final approval.

---

## Validation Results

Confirmed: GET endpoint, response fields, error format and ownership check. Missing technical details flagged.

---

## Missing Information / Clarification Questions

Authentication mechanism, parameter data types, full response schema and additional error codes are not specified.

---

*This specification is in Draft status and pending Engineering Manager review. Unresolved fields are marked as 'Pending Clarification'.*
