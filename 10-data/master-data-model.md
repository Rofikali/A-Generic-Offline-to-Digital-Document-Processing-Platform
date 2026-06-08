# Master Data Model

## Purpose

Define authoritative sources of truth.

---

# Master Data Domains

Student

Guardian

Institution

Document

User

Role

Permission

Workflow

Location

Academic Structure

---

# Student Master

Authoritative Source:

Student Service

Owned By:

Admissions Domain

---

# Institution Master

Authoritative Source:

Tenant Service

Owned By:

Organization Domain

---

# User Master

Authoritative Source:

Identity Service

Owned By:

Security Domain

---

# Location Master

Country

State

District

Village

Postal Codes

---

# Academic Master

Academic Year

Class

Section

Subject

Department

---

# Governance Rule

Every master data entity has:

Owner

Version

Audit History

Lifecycle

Validation Rules

---

# Golden Record Principle

One logical entity.

One authoritative record.

No duplicates.
