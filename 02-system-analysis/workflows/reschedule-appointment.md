
# Reschedule Appointment Workflow

```mermaid
flowchart TD
    A([Start]) --> B[Check Employee Permission]
    B --> C{Permission Granted?}
    C -->|No| X[Access Denied]
    C -->|Yes| D[Select Appointment]
    D --> E{Appointment Modifiable?}
    E -->|No| F[Show Validation Error]
    E -->|Yes| G[Edit Appointment Details]
    G --> H[Validate Working Hours]
    H --> I{Within Working Hours?}
    I -->|No| R[Show Validation Error]
    I -->|Yes| J[Check Appointment Conflicts]
    J --> K{Conflict Exists?}
    K -->|Yes| R
    K -->|No| L[Enter Change Reason]
    L --> M[Update Appointment]
    M --> N[Record Change History]
    N --> O([End])
    R --> G
    F --> O
    X --> O
```
