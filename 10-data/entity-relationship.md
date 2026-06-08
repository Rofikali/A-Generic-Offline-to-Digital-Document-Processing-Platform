# Entity Relationship Model

## Core Entities

Tenant

User

Role

Document

OCR Result

Extraction Result

Validation Result

Workflow Task

Student

Guardian

Audit Log

---

# Tenant

1 Tenant

↓

Many Users

Many Documents

Many Students

Many Reports

---

# Student

1 Student

↓

Many Documents

Many Workflow Tasks

Many Audit Records

---

# Document

1 Document

↓

1 OCR Result

↓

1 Extraction Result

↓

1 Validation Result

---

# User

1 User

↓

Many Actions

Many Audit Logs

Many Workflow Tasks

---

# Role

1 Role

↓

Many Permissions

---

# Relationship Summary

Tenant → Users

1:N

Tenant → Students

1:N

Tenant → Documents

1:N

Student → Documents

1:N

Document → OCR Result

1:1

Document → Extraction Result

1:1

Document → Validation Result

1:1

User → Audit Logs

1:N
