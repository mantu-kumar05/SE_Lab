# Experiment 7: Sequence Diagram

**Case study:** Complaint Portal

**Aim:** Show the message flow for submitting a complaint.

```mermaid
sequenceDiagram
    actor U as User
    participant J as JSP page
    participant S as Servlet
    participant D as DAO
    participant DB as MySQL
    U->>J: Fill complaint form
    J->>S: POST request
    S->>S: Check session and input
    alt valid
        S->>D: save(complaint)
        D->>DB: INSERT with prepared statement
        DB-->>D: complaint id
        D-->>S: success
        S-->>U: Show complaint id
    else invalid
        S-->>U: Show error
    end
```
