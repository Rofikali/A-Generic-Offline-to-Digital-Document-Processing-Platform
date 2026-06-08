# Student Module LLD

## Use Case

Create Student

---

API

POST /students

↓

StudentApplicationService

↓

Student Aggregate

↓

Validation Service

↓

Repository

↓

Domain Event

StudentCreated

---

Database Tables

students

guardians

addresses

enrollments

---

Business Rules

Student must have name.

Student must have DOB.

Duplicate students not allowed.

Guardian mandatory for minors.