# System Architecture

## 1. Architecture Overview

The Appointment Management System follows a **Modular Monolith** architecture with **Clean Architecture** principles.

The system is designed as a single deployable application with clearly separated functional modules and architectural layers.

This approach provides maintainability, separation of concerns, and flexibility for future development without introducing unnecessary distributed-system complexity.

## 2. Architectural Style

- **Modular Monolith:** The application is organized into independent functional modules within a single deployable system.
- **Clean Architecture:** Business logic is separated from infrastructure and external dependencies.
- **Layered Separation:** Each layer has clearly defined responsibilities and dependencies.

## 3. Functional Modules

### Identity and Access Management
Responsible for:
- User authentication.
- Employee accounts.
- Role management.
- Permission management.
- Department-specific role assignments.
- Authorization.

### Organization Management
Responsible for:
- Department management.
- Employee management.
- Employee department assignments.
- Employee working schedules.
- Service management.

### Appointment Management
Responsible for:
- Appointment creation.
- Appointment modification and rescheduling.
- Appointment cancellation.
- Appointment status management.
- Attendance recording.
- Appointment history.

### Client Management
Responsible for:
- Client registration.
- Client basic information.
- Client information retrieval within authorized department access.

## 4. Architectural Layers

### Presentation Layer
- Exposes application endpoints.
- Handles incoming HTTP requests.
- Performs request validation.
- Returns API responses.

### Application Layer
- Implements application use cases.
- Coordinates business operations.
- Enforces application-level authorization.
- Defines interfaces for infrastructure dependencies.

### Domain Layer
- Contains core business entities.
- Defines business rules and domain logic.
- Maintains domain invariants.

### Infrastructure Layer
- Implements data persistence.
- Provides database access.
- Implements external service integrations.
- Handles technical infrastructure concerns.

## 5. High-Level Architecture Diagram

```mermaid
flowchart TB
    Client["API Client"]

    subgraph Application["Appointment Management Application"]
        API["Presentation Layer"]

        subgraph Core["Application Core"]
            APP["Application Layer"]
            DOMAIN["Domain Layer"]
        end

        INFRA["Infrastructure Layer"]

        subgraph Modules["Functional Modules"]
            IAM["Identity & Access Management"]
            ORG["Organization Management"]
            APPT["Appointment Management"]
            CL["Client Management"]
        end
    end

    DB[("Relational Database")]

    Client --> API
    API --> APP
    APP --> DOMAIN
    APP --> Modules
    Modules --> INFRA
    INFRA --> DB
```

## 6. Security and Authorization

The system uses Role-Based Access Control (RBAC).

- Permissions are assigned to roles.
- Employees receive roles within their assigned departments.
- Access to department-related data is restricted by department assignments.
- Authorization is enforced on the backend.
- Managers can access organization-wide information according to their permissions.

## 7. Data Management

The system uses a relational database to maintain relationships between users, employees, departments, services, clients, and appointments.

Data access and persistence are handled through the Infrastructure Layer.

## 8. Architectural Constraints

- The application is deployed as a single unit.
- Functional modules maintain clear responsibilities.
- Business logic must not depend on infrastructure implementations.
- Department-based access restrictions must be enforced consistently.
- The architecture should support future feature extensions without unnecessary complexity.

## 9. Future Implementation Direction

The architecture is intended to guide a future implementation using the .NET ecosystem.

Specific frameworks, libraries, database technologies, and implementation patterns will be documented during the implementation phase.
