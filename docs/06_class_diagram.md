# Experiment 6: Class Diagram

**Case study:** Complaint Portal

**Aim:** Show the classes and their relationships.

```mermaid
classDiagram
    class User {
        -int id
        -String email
        -String role
        +login() boolean
        +logout() void
    }
    class Complaint {
        -int id
        -String title
        -String status
        +submit() void
        +changeStatus(String) boolean
    }
    class UserDAO {
        +findByEmail(String) User
        +save(User) void
    }
    class ComplaintDAO {
        +save(Complaint) void
        +findByUser(int) List
        +findAll() List
    }
    User "1" --> "*" Complaint : raises
    UserDAO ..> User
    ComplaintDAO ..> Complaint
```
