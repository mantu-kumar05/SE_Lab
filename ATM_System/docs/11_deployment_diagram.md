# Experiment 11: Component and Deployment Diagram

**Case study:** ATM System

**Aim:** Show where each part runs.

```mermaid
flowchart LR
    subgraph T[ATM terminal]
        R[Card reader] --- S[ATM software]
        K[Keypad and screen] --- S
        D[Cash dispenser] --- S
        P[Printer] --- S
    end
    S <-->|encrypted network| H[Bank server]
    H --> DB[(Bank database)]
```
