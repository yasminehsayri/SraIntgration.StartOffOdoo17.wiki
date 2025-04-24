```mermaid
graph TD
    A[Start] --> B{Is the candidate selected?}
    B -- Yes --> C[Create Employee Record]
    B -- No --> D[End Process]
    C --> E[Assign Job Role]
    E --> F[Assign Equipment and Access]
    F --> G[Onboarding Completion]
    G --> H[Employee Starts Work]
    
    H --> I{Is employee leaving?}
    I -- Yes --> J[Offboarding Initiated]
    J --> K[Revoke Equipment and Access]
    K --> L[End Process]
    I -- No --> M[Continue Employment]
    
    style A fill:#4C9BFC,stroke:#1A73E8,stroke-width:2px
    style B fill:#FFD700,stroke:#FFA500,stroke-width:2px
    style C fill:#A5D6A7,stroke:#388E3C,stroke-width:2px
    style D fill:#E57373,stroke:#D32F2F,stroke-width:2px
    style E fill:#FFEB3B,stroke:#FBC02D,stroke-width:2px
    style F fill:#FF7043,stroke:#E64A19,stroke-width:2px
    style G fill:#81C784,stroke:#388E3C,stroke-width:2px
    style H fill:#64B5F6,stroke:#1E88E5,stroke-width:2px
    style I fill:#FFEB3B,stroke:#FBC02D,stroke-width:2px
    style J fill:#FF7043,stroke:#E64A19,stroke-width:2px
    style K fill:#E57373,stroke:#D32F2F,stroke-width:2px
    style L fill:#FFEB3B,stroke:#FBC02D,stroke-width:2px
    style M fill:#81C784,stroke:#388E3C,stroke-width:2px
