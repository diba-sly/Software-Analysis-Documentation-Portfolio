
# Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--|| EMPLOYEE : belongs_to

    EMPLOYEE ||--o{ EMPLOYEE_DEPARTMENT : assigned_to
    DEPARTMENT ||--o{ EMPLOYEE_DEPARTMENT : includes

    EMPLOYEE_DEPARTMENT ||--o{ EMPLOYEE_DEPARTMENT_ROLE : has
    ROLE ||--o{ EMPLOYEE_DEPARTMENT_ROLE : assigned

    DEPARTMENT ||--o{ SERVICE : offers

    EMPLOYEE ||--o{ EMPLOYEE_SERVICE : qualified_for
    SERVICE ||--o{ EMPLOYEE_SERVICE : requires

    EMPLOYEE_DEPARTMENT ||--o{ EMPLOYEE_WORKING_HOURS : defines

    CLIENT ||--o{ APPOINTMENT : books
    DEPARTMENT ||--o{ APPOINTMENT : manages
    SERVICE ||--o{ APPOINTMENT : selected_for
    EMPLOYEE ||--o{ APPOINTMENT : specialist

    EMPLOYEE ||--o{ APPOINTMENT : creates

    APPOINTMENT ||--o{ APPOINTMENT_HISTORY : has
    EMPLOYEE ||--o{ APPOINTMENT_HISTORY : changes

    USER {
        int id PK
        string username UK
        string password_hash
        boolean is_active
    }

    EMPLOYEE {
        int id PK
        int user_id FK
        string first_name
        string last_name
        string email
        boolean is_active
    }

    DEPARTMENT {
        int id PK
        string name
        string description
    }

    ROLE {
        int id PK
        string name
        string description
    }

    EMPLOYEE_DEPARTMENT {
        int id PK
        int employee_id FK
        int department_id FK
    }

    EMPLOYEE_DEPARTMENT_ROLE {
        int employee_department_id FK
        int role_id FK
    }

    SERVICE {
        int id PK
        int department_id FK
        string name
        int duration_minutes
    }

    EMPLOYEE_SERVICE {
        int employee_id FK
        int service_id FK
    }

    EMPLOYEE_WORKING_HOURS {
        int id PK
        int employee_department_id FK
        string day_of_week
        time start_time
        time end_time
    }

    CLIENT {
        int id PK
        string first_name
        string last_name
        string phone_number
        string external_identifier
    }

    APPOINTMENT {
        int id PK
        int client_id FK
        int department_id FK
        int service_id FK
        int specialist_id FK
        int created_by_employee_id FK
        datetime start_at
        datetime end_at
        string status
        string cancellation_reason
        datetime created_at
        datetime updated_at
    }

    APPOINTMENT_HISTORY {
        int id PK
        int appointment_id FK
        int changed_by_employee_id FK
        string change_type
        string old_value
        string new_value
        string reason
        datetime changed_at
    }
```
