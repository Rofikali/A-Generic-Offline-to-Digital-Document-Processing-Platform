# Multi-Tenancy Strategy

## Objective

Support multiple organizations securely.

Examples:

School A

School B

School C

Hospital X

Accounting Firm Y

---

# Tenant Definition

A tenant is an isolated organization.

Each tenant owns:

Users

Documents

Records

Reports

Workflows

---

# Tenant Isolation Models

## Option 1

Shared Database

Shared Schema

Tenant ID Column

Pros:

Cheapest

Simple

Cons:

Highest risk

---

## Option 2

Shared Database

Separate Schemas

Pros:

Good isolation

Moderate cost

Recommended for growth.

---

## Option 3

Separate Databases

Pros:

Strongest isolation

Enterprise-ready

Cons:

Higher cost

---

# Recommended Path

Phase 1–3

Shared Database

Tenant Column

---

Phase 4

Schema Isolation

---

Phase 5

Enterprise Database Isolation

---

# Security Requirements

Tenant data must never leak.

Every query requires:

tenant_id

Validation mandatory.

No exceptions.
