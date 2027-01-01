# Use Case Analysis

## 1. Overview

This document describes the primary interactions between organizational employees and the Appointment Management System.

The use cases focus on the initial release (v1.0.0) and follow the defined department-based access control model.

## 2. Actors

| Actor | Description |
|---|---|
| Employee | An organizational employee who manages appointments and accesses information within assigned departments. |
| Manager | An employee with organization-wide access and management capabilities. |

Specialists are employees with additional service qualifications and appointment-related responsibilities.

## 3. Use Case Catalog

| ID | Use Case | Primary Actor |
|---|---|---|
| UC-001 | Manage Departments | Manager |
| UC-002 | Manage Services | Manager |
| UC-003 | Manage Employee Assignments | Manager |
| UC-004 | Manage Specialist Availability | Authorized Employee |
| UC-005 | Manage Client Information | Employee |
| UC-006 | Create Appointment | Employee |
| UC-007 | View and Search Appointments | Employee / Manager |
| UC-008 | Reschedule Appointment | Employee |
| UC-009 | Cancel Appointment | Employee |
| UC-010 | Record Client Attendance | Employee |

## 4. Use Case Specifications

### UC-006: Create Appointment

**Primary Actor:** Employee

**Preconditions:**
- The employee is authenticated.
- The employee has access to the relevant department.
- The selected specialist is qualified to provide the requested service.

**Main Flow:**
1. The employee selects a department.
2. The employee selects a service.
3. The employee selects a qualified specialist.
4. The system displays the specialist's available time slots.
5. The employee selects a suitable time slot.
6. The employee selects an existing client or registers a new client.
7. The system validates specialist availability.
8. The system creates and confirms the appointment.

**Alternative Flows:**
- If the selected time slot is no longer available, the system asks the employee to select another slot.
- If the employee does not have access to the selected department, the operation is rejected.

**Postconditions:**
- The appointment is saved.
- The appointment is associated with the selected department, service, client, and specialist.

### UC-008: Reschedule Appointment

**Primary Actor:** Employee

**Preconditions:**
- The employee has access to the appointment's department.
- The appointment is eligible for rescheduling.

**Main Flow:**
1. The employee selects an existing appointment.
2. The employee requests a new date and time.
3. The employee records the rescheduling requester and reason.
4. The system validates the specialist's availability.
5. The system updates the appointment.
6. The system preserves the previous appointment details in the history.

**Postconditions:**
- The appointment reflects the new schedule.
- The previous schedule and rescheduling details are retained.

### UC-010: Record Client Attendance

**Primary Actor:** Employee

**Preconditions:**
- The employee has access to the appointment's department.
- The appointment exists.

**Main Flow:**
1. The employee selects an appointment.
2. The employee records the client's attendance status.
3. The system saves the attendance information.

**Postconditions:**
- The appointment contains the recorded attendance status.

## 5. Access Control Considerations

All use cases involving department-specific information must enforce the access control rules defined in `access-control-model.md`.

Managers can perform authorized operations across all departments.

Employees can only perform operations within their assigned departments.

## 6. Scope Notes

The use cases in this document describe the initial release unless a different release is explicitly specified.

Calendar-based appointment management, recurring appointments, and customer self-service are outside the scope of v1.0.0.
