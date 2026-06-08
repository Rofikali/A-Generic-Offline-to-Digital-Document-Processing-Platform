# FastAPI Project Structure

## Objective

Create a scalable enterprise-grade codebase.

---

automate-school-data/

apps/
│
├── api/
│ ├── v1/
│ ├── routers/
│ ├── dependencies/
│ └── middleware/
│
├── application/
│ ├── commands/
│ ├── queries/
│ ├── services/
│ └── dto/
│
├── domain/
│ ├── entities/
│ ├── aggregates/
│ ├── value_objects/
│ ├── repositories/
│ ├── events/
│ └── specifications/
│
├── infrastructure/
│ ├── database/
│ ├── repositories/
│ ├── storage/
│ ├── cache/
│ ├── messaging/
│ └── integrations/
│
├── workers/
│
├── tests/
│
├── docs/
│
└── scripts/

---

# Dependency Direction

API

↓

Application

↓

Domain

↑

Infrastructure

Domain never depends on infrastructure.