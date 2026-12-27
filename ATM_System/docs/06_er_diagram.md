# Experiment 6: ER Diagram

**Case study:** ATM System

**Aim:** Model the bank data used by the ATM.

```mermaid
erDiagram
    CUSTOMER ||--o{ ACCOUNT : owns
    ACCOUNT ||--o{ CARD : has
    ACCOUNT ||--o{ TRANSACTION : records
    ATM ||--o{ TRANSACTION : handles
    CUSTOMER {
        int customer_id PK
        string name
        string phone
    }
    ACCOUNT {
        string account_no PK
        int customer_id FK
        decimal balance
    }
    CARD {
        string card_no PK
        string account_no FK
        string pin_hash
        string status
    }
    TRANSACTION {
        int txn_id PK
        string account_no FK
        int atm_id FK
        string type
        decimal amount
        datetime time
    }
    ATM {
        int atm_id PK
        string location
        decimal cash_available
    }
```
