# Aggregates

## Purpose

Consistency boundary.

Transaction boundary.

---

# Student Aggregate

Root:

Student

Contains:

Guardian

Address

Enrollment

Academic Records

---

# Document Aggregate

Root:

Document

Contains:

Versions

OCR Result

Extraction Result

Validation Result

---

# Workflow Aggregate

Root:

Workflow

Contains:

Tasks

Approvals

Escalations

---

# Rules

External systems access aggregate root only.

Never directly modify child entities.

Maintain invariants inside aggregate.