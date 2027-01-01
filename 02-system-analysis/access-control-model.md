# Access Control Model

## 1. Overview

The system uses Role-Based Access Control (RBAC) combined with department-based data access restrictions.

Roles define what employees are allowed to do, while department assignments determine which department's data they can access.

## 2. User and Employee Model

- **User:** Represents an account used to authenticate with the system.
- **Employee:** Represents an individual's membership in the organization.
- Each employee must have exactly one user account.
- Employees can be assigned to multiple departments.

## 3. Roles and Permissions

- A Role represents a set of permissions.
- Permissions define which operations an employee can perform.
- Each role can contain multiple permissions.
- A permission can be assigned to multiple roles.
- Employees receive roles through their department assignments.
- An employee may have different roles in different departments.

### Example Permissions

| Permission | Description |
|---|---|
| `Appointment.View` | View appointments |
| `Appointment.Create` | Create appointments |
| `Appointment.Update` | Modify appointments |
| `Appointment.Cancel` | Cancel appointments |
| `Appointment.Complete` | Complete appointments |
| `Client.View` | View client information |
| `Client.Create` | Register clients |
| `Department.Manage` | Manage departments |
| `Employee.Manage` | Manage employee assignments |
| `Role.Manage` | Manage roles and permissions |

## 4. Department-Based Access

- Employees can access data only within their assigned departments.
- Permissions are evaluated within the context of the selected department.
- Employees cannot access appointment or client information belonging to unassigned departments.
- Managers can access organization-wide information according to their assigned permissions.

## 5. Authorization Rules

- Every protected operation must be authorized on the backend.
- Having a role in one department does not grant the same permissions in another department.
- Access to an appointment requires both department access and the relevant permission.
- Access to client information is restricted by department assignments.

## 6. Scope and Constraints

The initial version uses a predefined set of permissions and role assignments.

The following capabilities are outside the initial scope:

- Individual employee permissions outside role assignments.
- Field-level data permissions.
- Custom permission rules for individual records.
- External customer account permissions.
