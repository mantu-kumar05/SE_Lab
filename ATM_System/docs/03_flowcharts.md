# Experiment 3: Flowcharts

**Case study:** ATM System

**Aim:** Draw the flowcharts of the ATM operations.

## 3.1 Overall working
```mermaid
flowchart TD
    A([Start]) --> B[/Insert card/]
    B --> C[/Enter PIN/]
    C --> D{PIN correct?}
    D -- No --> E{3 wrong attempts?}
    E -- No --> C
    E -- Yes --> F[Block card]
    F --> Z([End])
    D -- Yes --> G{Select option}
    G -- Balance --> H[Show balance]
    G -- Withdraw --> I[Withdraw cash]
    G -- Deposit --> J[Deposit cash]
    G -- Change PIN --> K[Set new PIN]
    G -- Exit --> L[Eject card]
    H --> M{Another transaction?}
    I --> M
    J --> M
    K --> M
    M -- Yes --> G
    M -- No --> L
    L --> Z
```

## 3.2 Cash withdrawal
```mermaid
flowchart TD
    A([Start]) --> B[/Enter amount/]
    B --> C{Multiple of 100 and within limit?}
    C -- No --> X[Show invalid amount]
    C -- Yes --> D{Balance enough?}
    D -- No --> Y[Show insufficient balance]
    D -- Yes --> E{ATM has enough cash?}
    E -- No --> W[Show cash not available]
    E -- Yes --> F[Debit account]
    F --> G[Dispense cash]
    G --> H[/Print receipt if asked/]
    H --> Z([End])
    X --> Z
    Y --> Z
    W --> Z
```

## 3.3 Cash deposit
```mermaid
flowchart TD
    A([Start]) --> B[/Insert notes/]
    B --> C[Count and verify notes]
    C --> D{All notes genuine?}
    D -- No --> E[Return notes]
    D -- Yes --> F{Customer confirms amount?}
    F -- No --> E
    F -- Yes --> G[Credit account]
    G --> H[/Print receipt if asked/]
    H --> Z([End])
    E --> Z
```

## 3.4 PIN change
```mermaid
flowchart TD
    A([Start]) --> B[/Enter new PIN twice/]
    B --> C{4 digits and both match?}
    C -- No --> B
    C -- Yes --> D[Save encrypted PIN]
    D --> E[Show success]
    E --> Z([End])
```
