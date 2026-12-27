# Experiment 2: Software Requirements Specification

**Case study:** Complaint Portal

**Aim:** Write the SRS for the system.

## 1. Introduction
Purpose: describe what the Complaint Portal must do. Users: **User** and **Admin**.

## 2. Functional requirements
| ID | Requirement |
|---|---|
| FR1 | A user can create an account |
| FR2 | A user or admin can log in and log out |
| FR3 | A user can submit a complaint with title, category and description |
| FR4 | A user can see only their own complaints and their status |
| FR5 | An admin can see all complaints |
| FR6 | An admin can change the status and add a remark |

## 3. Non-functional requirements
| ID | Requirement |
|---|---|
| NFR1 | Passwords are stored as salted hashes |
| NFR2 | Database queries use prepared statements |
| NFR3 | Pages open within 3 seconds with 50 concurrent users |
| NFR4 | Access is controlled by role and session |

## 4. Environment
Java, JSP, Servlets, JDBC, MySQL, Apache Tomcat, any modern browser.
