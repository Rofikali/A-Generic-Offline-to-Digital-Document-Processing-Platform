# Dependency Injection

## Objective

Avoid tight coupling.

---

# Principles

Depend on abstractions.

Not implementations.

---

# Example

Application Service

↓

StudentRepository Interface

↓

PostgresStudentRepository

---

# Benefits

Testability

Replaceability

Maintainability

---

# Rules

No direct infrastructure imports in domain layer.

No global service instances.

Use FastAPI Depends() only at API boundary.