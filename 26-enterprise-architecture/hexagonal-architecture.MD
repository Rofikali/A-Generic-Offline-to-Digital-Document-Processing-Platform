# Hexagonal Architecture

## Goal

Business logic must not depend on frameworks.

---

# Core

Domain Layer

Entities

Value Objects

Business Rules

---

# Application Layer

Use Cases

Commands

Queries

Services

---

# Ports

Interfaces

Repositories

External APIs

---

# Adapters

FastAPI

PostgreSQL

Redis

OCR Providers

Email Providers

---

Rule

Frameworks stay outside.

Business logic stays inside.