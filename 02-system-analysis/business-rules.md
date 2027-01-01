# Business Rules

## 1. Access Control

**BR-0101 – Role-Based Permissions**

Each Role shall be associated with a set of permissions. Employees can perform operations only when their assigned roles grant the required permission.

**BR-0102 – Department-Based Access**

Employees can access appointment and client information only within their assigned departments.

**BR-0103 – Department Assignment**

An employee can be assigned to multiple departments but can work in only one department at a time.

**BR-0104 – Department-Scoped Roles**

Roles are assigned to employees within specific department assignments. Having a role in one department does not automatically grant the same permissions in another department.

**BR-0105 – Combined Access Validation**

Access to protected department data requires both an active department assignment and the relevant permission.

**BR-0106 – Backend Authorization**

All authorization rules must be enforced on the backend, regardless of the user interface.

## 2. Appointment Scheduling

**BR-0201 – Required Information**

Every appointment must be associated with a client, department, service, and specialist.

**BR-0202 – Specialist Assignment**

A specialist must be selected when creating an appointment. Only employees qualified for a specific service can be assigned as specialists for appointments involving that service.

**BR-0203 – Appointment Duration**

The employee creating an appointment must specify its duration.

**BR-0204 – Specialist Working Hours**

An appointment must fall within the assigned specialist's working hours for the relevant department.

**BR-0205 – Appointment Conflicts**

A specialist cannot have overlapping appointments.

## 3. Appointment Modification and Cancellation

**BR-0301 – Modification Permission**

Only employees with the required permission can modify appointments.

**BR-0302 – Appointment History**

Every significant appointment change must be recorded with the responsible employee, timestamp, change type, and relevant old and new values.

**BR-0304 – Appointment Modification Validation**

All scheduling constraints, including working hours and appointment conflicts, must be revalidated when an appointment is modified.

**BR-0305 – Client Immutability During Rescheduling**

The client associated with an existing appointment cannot be changed during rescheduling.

**BR-0306 – Finalized Appointments**

Completed and cancelled appointments cannot be modified.

**BR-0307 – Cancellation Reason**

A cancellation reason is mandatory when cancelling an appointment.

## 4. Appointment Status and Attendance

**BR-0401 – Appointment Status**

An appointment can have one of the following statuses:

- Upcoming
- Completed
- Cancelled

**BR-0402 – Unknown Status**

When an appointment reaches its start time without being completed or cancelled, its effective status is considered Unknown.

Unknown is calculated by the application and does not need to be stored in the database.

**BR-0403 – Attendance Recording**

When completing an appointment, the employee must record the client's attendance status:

- Attended
- No-Show

**BR-0404 – Status Update Permission**

Only employees with the required permission can complete or cancel appointments.

## 5. Employee Working Hours

**BR-0501 – Working Schedule**

Each employee has a defined working schedule within their assigned departments.

**BR-0502 – Multiple Working Periods**

An employee may have multiple working periods within the same day.

**BR-0503 – Single Department at a Time**

An employee cannot be scheduled to work in multiple departments simultaneously.
