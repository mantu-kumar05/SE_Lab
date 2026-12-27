# Experiment 5: ER Diagram

**Case study:** Complaint Portal

**Aim:** Model the database.

```mermaid
erDiagram
    USERS ||--o{ COMPLAINTS : raises
    COMPLAINTS ||--o{ UPDATES : has
    USERS {
        int user_id PK
        string name
        string email UK
        string password_hash
        string role
    }
    COMPLAINTS {
        int complaint_id PK
        int user_id FK
        string title
        string category
        string description
        string status
        datetime created_at
    }
    UPDATES {
        int update_id PK
        int complaint_id FK
        string status
        string remark
        datetime updated_at
    }
```
