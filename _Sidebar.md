```mermaid
sequenceDiagram
    participant HR as HR User
    participant API as API Endpoints
    participant DB as Database

    %% Onboarding: Create Employee
    HR->>API: POST /api/employees
    API->>DB: Create employee record
    DB-->>API: Return employee ID
    API-->>HR: 201 Created with employee data

    %% Onboarding: Assign Equipment
    HR->>API: POST /api/equipment/assign
    API->>DB: Assign equipment to employee
    DB-->>API: Assignment confirmed
    API-->>HR: 200 OK with assignment info

    %% Onboarding: Grant Access
    HR->>API: POST /api/access/grant
    API->>DB: Grant access rights
    DB-->>API: Access granted
    API-->>HR: 200 OK with access details

    %% Offboarding: Start Process
    HR->>API: POST /api/offboarding/start
    API->>DB: Mark employee as leaving
    DB-->>API: Status updated
    API-->>HR: 200 OK Offboarding started

    %% Offboarding: Revoke Access
    HR->>API: POST /api/access/revoke
    API->>DB: Revoke employee access
    DB-->>API: Access revoked
    API-->>HR: 200 OK Access revoked

    %% Offboarding: Return Equipment
    HR->>API: POST /api/equipment/return
    API->>DB: Unassign equipment
    DB-->>API: Equipment returned
    API-->>HR: 200 OK Equipment returned

    %% Offboarding: Complete Process
    HR->>API: POST /api/offboarding/complete
    API->>DB: Finalize offboarding
    DB-->>API: Employee status set to offboarded
    API-->>HR: 200 OK Offboarding complete
```
