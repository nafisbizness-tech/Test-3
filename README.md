flowchart LR
    A[Clients: POS / Web / Mobile] --> G[API Gateway & Auth]
    G --> WS[(WebSocket Service)]
    G --> O[Order Service]
    G --> M[Menu Service]
    G --> R[Reservation Service]
    G --> I[Inventory Service]
    G --> P[Payment Service]
    G --> D[Delivery Service]
    G --> C[CRM Service]
    G --> S[Staff Service]
    G --> X[Analytics Service]

    O --> Q[[Job Queue]]
    P --> Q
    D --> Q
    Q --> N[Notification Worker]

    subgraph Data[Data Layer]
        PG[(PostgreSQL)]
        REDIS[(Redis Cache / Session)]
        S3[(Object Storage)]
    end

    O --- PG
    M --- PG
    R --- PG
    I --- PG
    C --- PG
    S --- PG
    D --- PG
    X --- PG

    WS --- REDIS
    N --- S3
