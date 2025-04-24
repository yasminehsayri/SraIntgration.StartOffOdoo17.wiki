```mermaid
sequenceDiagram
    participant E as Employee
    participant F as Frontend
    participant SM as SalesModule
    participant DB as Database
    participant RS as ReportingService
    participant ON as OnboardingModule
    participant OFF as OffboardingModule
    participant EQ as EquipmentManager
    participant ACC as AccessControl

    E->>F: Select to Start Onboarding (Employee Info)
    F->>ON: Create Employee Record (Employee Info)
    ON->>DB: Store Employee Data
    DB-->>ON: Employee Record Created
    ON-->>F: Onboarding Completed
    F-->>E: Show Onboarding Confirmation

    E->>F: Assign Job Role
    F->>ON: Assign Job Role to Employee
    ON->>DB: Update Employee Record with Role
    DB-->>ON: Role Assigned
    ON-->>F: Role Assignment Successful
    F-->>E: Job Role Assigned

    E->>F: Attach Equipment and Access
    F->>EQ: Assign Equipment to Employee
    EQ->>DB: Update Employee Equipment Record
    EQ-->>F: Equipment Assigned
    F->>ACC: Assign Access Permissions
    ACC->>DB: Update Employee Access Record
    ACC-->>F: Access Assigned
    F-->>E: Equipment and Access Granted

    E->>F: Employee Starts Work
    F-->>E: Onboarding Complete, Start Work

    E->>F: Employee Leaving (Start Offboarding)
    F->>OFF: Initiate Offboarding (Employee Info)
    OFF->>DB: Mark Employee as Leaving
    DB-->>OFF: Employee Marked as Leaving
    OFF-->>F: Offboarding Process Started
    F-->>E: Offboarding Started

    E->>F: Revoke Equipment and Access
    F->>EQ: Revoke Equipment from Employee
    EQ->>DB: Update Employee Equipment Record
    EQ-->>F: Equipment Revoked
    F->>ACC: Revoke Access Permissions
    ACC->>DB: Update Employee Access Record
    ACC-->>F: Access Revoked
    F-->>E: Equipment and Access Revoked

    E->>F: Employee Offboarding Completed
    F->>OFF: Complete Offboarding Process
    OFF->>DB: Finalize Offboarding
    DB-->>OFF: Offboarding Finalized
    OFF-->>F: Offboarding Complete
    F-->>E: Offboarding Complete
```
