# Experiment 4: Data Flow Diagrams

**Case study:** Complaint Portal

**Aim:** Draw the level 0 and level 1 DFDs.

## Level 0
```mermaid
flowchart LR
    U[User] -->|details and complaint| P((Complaint Portal))
    P -->|status| U
    A[Admin] -->|status update| P
    P -->|complaint list| A
```

## Level 1
```mermaid
flowchart LR
    U[User] -->|credentials| P1((1 Authenticate))
    P1 <--> D1[(Users)]
    U -->|complaint| P2((2 Register complaint))
    P2 --> D2[(Complaints)]
    D2 --> P3((3 Track))
    P3 -->|status| U
    A[Admin] -->|update| P4((4 Resolve))
    P4 <--> D2
```
