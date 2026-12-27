# Experiment 9: Activity Diagram

**Case study:** ATM System

**Aim:** Show the activities with parallel work.

```mermaid
flowchart TD
    a([Start]) --> b[Request withdrawal]
    b --> c{Approved?}
    c -- No --> x[Show message]
    c -- Yes --> f[Fork]
    f --> d[Dispense cash]
    f --> e[Record transaction]
    d --> j[Join]
    e --> j
    j --> r[Eject card]
    x --> r
    r --> z([End])
```
