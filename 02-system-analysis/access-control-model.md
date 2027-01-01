# Access Control Model

## 1. Overview

The system uses a role-based and department-based access control model to ensure that employees can only access organizational information within their assigned scope.

Managers have organization-wide access, while employees are restricted to their assigned departments.

## 2. Employee Roles and Assignments

All organizational users are employees. Doctors and specialists are not separate user types or entities.

Employees may have different organizational roles and responsibilities, which determine their access permissions and capabilities.

Each employee may have:

One or more organizational roles.

Access to one or multiple departments.

Qualifications to provide specific services, where applicable.

Managers have organization-wide access, while other employees are restricted to their assigned departments.

Specialists are employees with the qualifications required to provide specific services and be assigned to appointments.

## 3. Access Control Rules

| ID | Rule |
|---|---|
| AC-001 | Employees shall only access information belonging to their assigned departments. |
| AC-002 | Employees may be assigned to multiple departments. |
| AC-003 | Managers shall have access to information across all departments. |
| AC-004 | Appointment management operations shall respect the user's department access permissions. |
| AC-005 | Specialists shall only be assigned to services they are authorized to provide. |
| AC-006 | Department access permissions shall be enforced on the backend. |
| AC-007 | Users shall not gain additional access by manipulating request parameters or identifiers. |

## 4. Access Scope Matrix

| Resource | Employee | Manager |
|---|---|---|
| Department Information | Assigned Departments | All Departments |
| Service Information | Assigned Departments | All Departments |
| Employee Information | Assigned Departments | All Departments |
| Client Information | Assigned Departments | All Departments |
| Appointments | Assigned Departments | All Departments |
| Specialist Availability | Assigned Departments | All Departments |

## 5. Authorization Principles

- Access permissions must be validated on every relevant backend operation.
- Department assignments determine the scope of employee access.
- Managers are not restricted by department assignments.
- Unauthorized access attempts must be rejected.
- Access control must apply consistently to list, search, detail, create, update, and delete operations.

## 6. Out of Scope

The following access control capabilities are not included in the current system scope:

- Customer-facing access and self-service permissions.
- Fine-grained field-level permissions.
- Medical record access management.
- Custom permission configuration for individual employees.
