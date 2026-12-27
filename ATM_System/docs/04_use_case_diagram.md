# Experiment 4: Use Case Diagram

**Case study:** ATM System

**Aim:** Show what each actor can do.

```mermaid
flowchart LR
    C([Customer])
    T([Technician])
    B([Bank server])
    subgraph ATM
        P((Verify PIN))
        Q((Check balance))
        W((Withdraw))
        D((Deposit))
        N((Change PIN))
        R((Refill cash))
    end
    C --- Q
    C --- W
    C --- D
    C --- N
    T --- R
    Q -. include .-> P
    W -. include .-> P
    D -. include .-> P
    N -. include .-> P
    P --- B
```
