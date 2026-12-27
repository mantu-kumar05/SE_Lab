# Experiment 8: Activity Diagram

**Case study:** Complaint Portal

**Aim:** Show the workflow of a complaint.

```mermaid
flowchart TD
    a([Start]) --> b[Log in]
    b --> c{Valid?}
    c -- No --> b
    c -- Yes --> d[Submit complaint]
    d --> e[Admin reviews]
    e --> f[Work on complaint]
    f --> g[Mark resolved]
    g --> h{User satisfied?}
    h -- No --> f
    h -- Yes --> i[Close]
    i --> j([End])
```
