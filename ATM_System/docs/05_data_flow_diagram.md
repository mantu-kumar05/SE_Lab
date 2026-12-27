# Experiment 5: Data Flow Diagrams

**Case study:** ATM System

**Aim:** Draw the level 0 and level 1 DFDs.

## Level 0
```mermaid
flowchart LR
    C[Customer] -->|card, PIN, request| P((ATM System))
    P -->|cash, receipt, message| C
    P <-->|verification and transaction| B[Bank]
```

## Level 1
```mermaid
flowchart LR
    C[Customer] -->|card and PIN| P1((1 Authenticate))
    P1 <--> D1[(Accounts)]
    C -->|request| P2((2 Process transaction))
    P2 <--> D1
    P2 --> D2[(Transactions)]
    P2 --> P3((3 Dispense and print))
    P3 -->|cash and receipt| C
```
