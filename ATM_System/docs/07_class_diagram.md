# Experiment 7: Class Diagram

**Case study:** ATM System

**Aim:** Show the classes and their relationships.

```mermaid
classDiagram
    class ATM {
        -int cash
        +authenticate(Card, pin) boolean
        +run() void
    }
    class Card {
        -String cardNo
        -boolean blocked
        +block() void
    }
    class Account {
        -String accountNo
        -double balance
        +debit(amount) boolean
        +credit(amount) void
    }
    class Transaction {
        <<abstract>>
        -double amount
        +execute() boolean
    }
    class Withdrawal
    class Deposit
    Transaction <|-- Withdrawal
    Transaction <|-- Deposit
    ATM --> Card : reads
    Card --> Account : linked to
    Transaction --> Account : updates
```
