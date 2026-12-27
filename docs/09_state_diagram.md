# Experiment 9: State Chart Diagram

**Case study:** Complaint Portal

**Aim:** Show the states of a complaint.

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> InProgress : admin accepts
    InProgress --> Resolved : work done
    Resolved --> InProgress : reopened
    Resolved --> Closed : confirmed
    Closed --> [*]
```
