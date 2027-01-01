# Entity Relationship Diagram (ERD)

```mermaid
erDiagram

    USER {
        int id PK
        string username UK
        string password_hash
        boolean is_active
    }

    EMPLOYEE {
        int id PK
        int user_id FK, UK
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

    EMPLOYEE_DEPARTMENT {
        int id PK
        int employee_id FK
        int department_id FK
    }

    ROLE {
        int id PK
        string name
        string description
    }

    PERMISSION {
        int id PK
        string code UK
        string description
    }

    ROLE_PERMISSION {
        int role_id PK, FK
        int permission_id PK, FK
    }

    EMPLOYEE_DEPARTMENT_ROLE {
        int employee_department_id PK, FK
        int role_id PK, FK
    }

    EMPLOYEE_GLOBAL_ROLE {
        int employee_id PK, FK
        int role_id PK, FK
    }

    SERVICE {
        int id PK
        int department_id FK
        string name
        string description
        boolean is_active
    }

    EMPLOYEE_SERVICE {
        int employee_department_id PK, FK
        int service_id PK, FK
    }

    EMPLOYEE_WORKING_HOURS {
        int id PK
        int employee_department_id FK
        int day_of_week
        time start_time
        time end_time
    }

    CLIENT {
        int id PK
        string first_name
        string last_name
        string phone_number
        string email
    }

    CLIENT_EXTERNAL_IDENTIFIER {
        int id PK
        int client_id FK
        string identifier_type
        string identifier_value
        string issuing_country
    }

    APPOINTMENT {
        int id PK
        int client_id FK
        int department_id FK
        int service_id FK
        int specialist_employee_id FK
        int created_by_employee_id FK
        datetime start_at
        int duration_minutes
        string status
        string cancellation_reason
        datetime created_at
        datetime updated_at
    }

    APPOINTMENT_HISTORY {
        int id PK
        int appointment_id FK
        int changed_by_employee_id FK
        string requester_type
        int requested_by_employee_id FK
        int requested_by_client_id FK
        string change_type
        text old_value
        text new_value
        string reason
        datetime changed_at
    }

    USER ||--|| EMPLOYEE : has

    EMPLOYEE ||--o{ EMPLOYEE_DEPARTMENT : assigned_to
    DEPARTMENT ||--o{ EMPLOYEE_DEPARTMENT : has

    EMPLOYEE_DEPARTMENT ||--o{ EMPLOYEE_DEPARTMENT_ROLE : has
    ROLE ||--o{ EMPLOYEE_DEPARTMENT_ROLE : assigned

    EMPLOYEE ||--o{ EMPLOYEE_GLOBAL_ROLE : has
    ROLE ||--o{ EMPLOYEE_GLOBAL_ROLE : assigned

    ROLE ||--o{ ROLE_PERMISSION : contains
    PERMISSION ||--o{ ROLE_PERMISSION : included_in

    DEPARTMENT ||--o{ SERVICE : offers

    EMPLOYEE_DEPARTMENT ||--o{ EMPLOYEE_SERVICE : qualifies_for
    SERVICE ||--o{ EMPLOYEE_SERVICE : requires

    EMPLOYEE_DEPARTMENT ||--o{ EMPLOYEE_WORKING_HOURS : defines

    CLIENT ||--o{ CLIENT_EXTERNAL_IDENTIFIER : has

    CLIENT ||--o{ APPOINTMENT : books
    DEPARTMENT ||--o{ APPOINTMENT : contains
    SERVICE ||--o{ APPOINTMENT : involves
    EMPLOYEE ||--o{ APPOINTMENT : specialist
    EMPLOYEE ||--o{ APPOINTMENT : creates

    APPOINTMENT ||--o{ APPOINTMENT_HISTORY : has
    EMPLOYEE ||--o{ APPOINTMENT_HISTORY : records
    EMPLOYEE o|--o{ APPOINTMENT_HISTORY : requests
    CLIENT o|--o{ APPOINTMENT_HISTORY : requests
```
