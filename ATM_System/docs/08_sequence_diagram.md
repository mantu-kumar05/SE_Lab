# Experiment 8: Sequence Diagram

**Case study:** ATM System

**Aim:** Show the message flow for a withdrawal.

```mermaid
sequenceDiagram
    actor C as Customer
    participant A as ATM
    participant B as Bank server
    C->>A: Insert card and enter PIN
    A->>B: Verify PIN
    B-->>A: Valid
    C->>A: Withdraw amount
    A->>B: Request debit
    alt balance enough
        B-->>A: Approved
        A-->>C: Dispense cash and receipt
    else not enough
        B-->>A: Declined
        A-->>C: Show insufficient balance
    end
    A-->>C: Eject card
```
