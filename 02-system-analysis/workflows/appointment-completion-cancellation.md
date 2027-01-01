
# Appointment Completion and Cancellation Workflow

```mermaid
flowchart TD
    A([Start]) --> B[Check Employee Permission]
    B --> C{Permission Granted?}
    C -->|No| X[Access Denied]
    C -->|Yes| D[Select Appointment]
    D --> E{Appointment Modifiable?}
    E -->|No| F[Show Validation Error]
    E -->|Yes| G{Choose Action}

    G -->|Cancel| H[Enter Cancellation Reason]
    H --> I[Set Status to Cancelled]
    I --> J[Record Change History]

    G -->|Complete| K[Select Attendance Status]
    K --> L[Set Status to Completed]
    L --> J

    J --> M([End])
    F --> M
    X --> M
```
