
# Entity Relationship Diagram

```mermaid
erDiagram
    DEPARTMENT ||--o{ SERVICE : offers
    EMPLOYEE ||--o{ EMPLOYEE_DEPARTMENT : assigned_to
    DEPARTMENT ||--o{ EMPLOYEE_DEPARTMENT : includes

    EMPLOYEE ||--o{ EMPLOYEE_ROLE : has
    ROLE ||--o{ EMPLOYEE_ROLE : assigned

    SERVICE ||--o{ EMPLOYEE_SERVICE : requires
    EMPLOYEE ||--o{ EMPLOYEE_SERVICE : qualified_for

    CLIENT ||--o{ APPOINTMENT : books
    DEPARTMENT ||--o{ APPOINTMENT : manages
    SERVICE ||--o{ APPOINTMENT : selected_for
    EMPLOYEE ||--o{ APPOINTMENT : specialist
```
