```mermaid
erDiagram

    USERS {
        int UniqueID PK
        string Username
        string PasswordHash
        boolean IsActive
    }

    EMPLOYEES {
        int UniqueID PK
        int UserId FK
        string FullName
        string Email
        string Phone
    }

    ROLES {
        int UniqueID PK
        string Name
        string Description
    }

    PERMISSIONS {
        int UniqueID PK
        string Code
        string Description
    }

    ROLES_PERMISSIONS {
        int RoleId PK, FK
        int PermissionId PK, FK
    }

    DEPARTMENT {
        int UniqueID PK
        string Title
        string Description
    }

    EMPLOYEES_DEPARTMENTS {
        int EmployeeId PK, FK
        int DepartmentId PK, FK
    }

    EMPLOYEE_ROLES {
        int EmployeeDepartmentId PK, FK
        int RoleId PK, FK
    }

    SERVICES {
        int UniqueID PK
        string Title
        string Description
        int DepartmentId FK
    }

    EMPLOYEE_DEPARTMENT_SERVICES {
        int EmployeeDepartmentId PK, FK
        int ServiceId PK, FK
    }

    EMPLOYEES_TIME_SHIFTS {
        int UniqueID PK
        int EmployeeDepartmentId FK
        int DayOfWeek
        time StartTime
        time EndTime
    }

    CLIENTS {
        int UniqueID PK
        string FullName
        string Email
        string Phone
    }

    APPOINTMENTS {
        int UniqueID PK
        int ClientId FK
        int ServiceId FK
        int SpecialistEmployeeId FK
        int BookingByEmployeeId FK
        datetime StartDateTime
        datetime EndDateTime
        string Status
        string ClientAttendance
        string CancellationReason
    }

    APPOINTMENTS_HISTORY {
        int UniqueID PK
        int AppointmentId FK
        int ServiceId FK
        int SpecialistEmployeeId FK
        datetime StartDateTime
        datetime EndDateTime
        string Status
        string ClientAttendance
        string CancellationReason
        datetime UpdatedDate
        int UpdatedBy FK
    }

    USERS ||--|| EMPLOYEES : has

    EMPLOYEES ||--o{ EMPLOYEES_DEPARTMENTS : assigned_to
    DEPARTMENT ||--o{ EMPLOYEES_DEPARTMENTS : has

    EMPLOYEES_DEPARTMENTS ||--o{ EMPLOYEE_ROLES : has
    ROLES ||--o{ EMPLOYEE_ROLES : assigned

    ROLES ||--o{ ROLES_PERMISSIONS : contains
    PERMISSIONS ||--o{ ROLES_PERMISSIONS : includes

    DEPARTMENT ||--o{ SERVICES : offers

    EMPLOYEES_DEPARTMENTS ||--o{ EMPLOYEE_DEPARTMENT_SERVICES : qualifies_for
    SERVICES ||--o{ EMPLOYEE_DEPARTMENT_SERVICES : assigned_to

    EMPLOYEES_DEPARTMENTS ||--o{ EMPLOYEES_TIME_SHIFTS : defines

    CLIENTS ||--o{ APPOINTMENTS : books
    SERVICES ||--o{ APPOINTMENTS : involves
    EMPLOYEES ||--o{ APPOINTMENTS : specialist
    EMPLOYEES ||--o{ APPOINTMENTS : books

    APPOINTMENTS ||--o{ APPOINTMENTS_HISTORY : has
    SERVICES ||--o{ APPOINTMENTS_HISTORY : references
    EMPLOYEES ||--o{ APPOINTMENTS_HISTORY : specialist
    EMPLOYEES ||--o{ APPOINTMENTS_HISTORY : updates
    ```
