# Clean Architecture

## Dependency Rule

Dependencies point inward.

Never outward.

---

Layers

Domain

↓

Application

↓

Infrastructure

↓

Presentation

---

Domain

No Frameworks

No Databases

No External Services

---

Application

Use Cases

Business Workflows

---

Infrastructure

Database

Queues

Email

Storage

---

Presentation

FastAPI

Admin UI

External APIs