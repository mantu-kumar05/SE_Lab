# Experiment 3: Use Case Diagram

**Case study:** Complaint Portal

**Aim:** Show what each actor can do.

```mermaid
flowchart LR
    U([User])
    A([Admin])
    subgraph Complaint Portal
        R((Register))
        L((Login))
        S((Submit complaint))
        T((Track status))
        V((View all complaints))
        C((Update status))
    end
    U --- R
    U --- L
    U --- S
    U --- T
    A --- L
    A --- V
    A --- C
```

Submit, track, view and update all require a successful login.
