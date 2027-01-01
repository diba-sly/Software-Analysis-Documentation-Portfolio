# Business Rules

## 1. Access Control

**BR-001 – Permission-Based Access**

Employees can perform system operations only when their assigned roles grant the required permissions.

**BR-002 – Department-Based Access**

Employees can access appointment and client information only within their assigned departments.

**BR-003 – Department Assignment**

An employee can be assigned to multiple departments but can work in only one department at a time.

## 2. Appointment Scheduling

**BR-004 – Required Information**

Every appointment must be associated with a client, department, service, and specialist.

**BR-005 – Specialist Assignment**

A specialist must be selected when creating an appointment.

**BR-006 – Appointment Duration**

The employee creating an appointment must specify its duration.

**BR-007 – Working Hours**

Appointments must be scheduled within the assigned specialist's working hours.

**BR-008 – Appointment Conflicts**

A specialist cannot have overlapping appointments.

## 3. Appointment Modification and Cancellation

**BR-009 – Modification Permission**

Only employees with the required permission can modify appointments.

**BR-010 – Rescheduling History**

Changes to appointment details must be recorded in the appointment history, including the employee making the change and the reason when applicable.

**BR-011 – Finalized Appointments**

Completed and cancelled appointments cannot be modified.

**BR-012 – Cancellation Reason**

A cancellation reason is mandatory when cancelling an appointment.

## 4. Appointment Status and Attendance

**BR-013 – Appointment Status**

An appointment can have one of the following statuses:

- Upcoming
- Completed
- Cancelled

**BR-014 – Unknown Status**

When an appointment reaches its start time without being completed or cancelled, its effective status is considered Unknown.

Unknown is calculated by the application and does not need to be stored in the database.

**BR-015 – Attendance Recording**

When completing an appointment, the employee must record the client's attendance status:

- Attended
- No-Show

**BR-016 – Status Update Permission**

Only employees with the required permission can complete or cancel appointments.

## 5. Employee Working Hours

**BR-017 – Working Schedule**

Each employee has a defined working schedule within their assigned departments.

**BR-018 – Multiple Working Periods**

An employee may have multiple working periods within the same day.

**BR-019 – Single Department at a Time**

An employee cannot be scheduled to work in multiple departments simultaneously.
