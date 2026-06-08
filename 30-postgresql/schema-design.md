# PostgreSQL Schema Design

## Multi-Tenant Structure

public

↓

identity

↓

document

↓

student

↓

workflow

↓

billing

↓

audit

---

# Benefits

Logical separation

Ownership clarity

Future scalability

---

# Naming Convention

students

documents

workflow_tasks

audit_logs

Always plural.