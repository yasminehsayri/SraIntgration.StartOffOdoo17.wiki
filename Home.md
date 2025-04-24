sequenceDiagram
    participant HR as HR User
    participant API as API Endpoints
    participant DB as Database

    %% Onboarding - Create Employee
    HR->>API: POST /api/employees {name, job_id, department, start_date}
    API->>DB: Create Employee Record
    DB-->>API: Employee ID
    API-->>HR: 201 Created {employee_id, name, job_id, department, start_date}

    %% Onboarding - Assign Equipment
    HR->>API: POST /api/equipment/assign {employee_id, equipment_ids}
    API->>DB: Assign Equipment to Employee
    DB-->>API: Assignment Confirmation
    API-->>HR: 200 OK {employee_id, equipment_ids}

    %% Onboarding - Grant Access
    HR->>API: POST /api/access/grant {employee_id, access_rights}
    API->>DB: Grant Access Rights
    DB-->>API: Access Granted
    API-->>HR: 200 OK {employee_id, access_rights}

    %% Offboarding - Start Process
    HR->>API: POST /api/offboarding/start {employee_id}
    API->>DB: Mark Employee as Leaving
    DB-->>API: Offboarding Initiated
    API-->>HR: 200 OK {employee_id, status: "leaving"}

    %% Offboarding - Revoke Access
    HR->>API: POST /api/access/revoke {employee_id}
    API->>DB: Revoke All Access
    DB-->>API: Access Revoked
    API-->>HR: 200 OK {employee_id, access_revoked: true}

    %% Offboarding - Return Equipment
    HR->>API: POST /api/equipment/return {employee_id}
    API->>DB: Unassign Equipment
    DB-->>API: Equipment Returned
    API-->>HR: 200 OK {employee_id, equipment_returned: true}

    %% Offboarding - Finalize
    HR->>API: POST /api/offboarding/complete {employee_id}
    API->>DB: Update Employee Status to Offboarded
    DB-->>API: Offboarding Complete
    API-->>HR: 200 OK {employee_id, status: "offboarded"}
