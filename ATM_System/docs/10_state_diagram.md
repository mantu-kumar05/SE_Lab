# Experiment 10: State Chart Diagram

**Case study:** ATM System

**Aim:** Show the states of the ATM.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> CardInserted : insert card
    CardInserted --> Authenticated : correct PIN
    CardInserted --> Idle : cancel or card blocked
    Authenticated --> Processing : select transaction
    Processing --> Authenticated : another transaction
    Processing --> Idle : eject card
    Idle --> OutOfService : no cash or fault
    OutOfService --> Idle : refill or repair
```
