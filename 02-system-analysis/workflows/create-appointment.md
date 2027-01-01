
# Create Appointment Workflow

```mermaid
flowchart TD
    A([Start]) --> B[Check Employee Permission]
    B --> C{Permission Granted?}
    C -->|No| X[Access Denied]
    C -->|Yes| D[Select Department]
    D --> E[Select or Register Client]
    E --> F[Select Service]
    F --> G[Select Specialist]
    G --> H[Enter Date, Time and Duration]
    H --> I[Validate Working Hours]
    I --> J{Within Working Hours?}
    J -->|No| R[Show Validation Error]
    J -->|Yes| K[Check Appointment Conflicts]
    K --> L{Conflict Exists?}
    L -->|Yes| R
    L -->|No| M[Create Appointment]
    M --> N([End])
    R --> H
    X --> N
```
