# Experiment 10: Component and Deployment Diagram

**Case study:** Complaint Portal

**Aim:** Show where each part of the system runs.

```mermaid
flowchart LR
    B[Browser] -->|HTTP or HTTPS| T
    subgraph T[Apache Tomcat server]
        J[JSP views] --- S[Servlets]
        S --- D[DAO layer]
    end
    D -->|JDBC| M[(MySQL)]
```
