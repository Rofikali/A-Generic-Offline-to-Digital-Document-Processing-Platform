# SOLID Principles

## Purpose

Create maintainable software.

Reduce technical debt.

Increase flexibility.

---

# S

Single Responsibility Principle

A class should have one reason to change.

Bad:

StudentService

* OCR
* Validation
* Storage

Good:

OCRService

ValidationService

StudentRepository

---

# O

Open Closed Principle

Open for extension.

Closed for modification.

Use:

Strategy Pattern

Factory Pattern

Plugin Architecture

---

# L

Liskov Substitution Principle

Derived classes must replace base classes safely.

Example:

EasyOCR

GoogleOCR

AzureOCR

All implement same interface.

---

# I

Interface Segregation Principle

Clients should not depend on methods they do not use.

Create small interfaces.

Avoid giant interfaces.

---

# D

Dependency Inversion Principle

Depend on abstractions.

Not concrete implementations.

Bad:

ValidationService(EasyOCR)

Good:

ValidationService(OCRInterface)
