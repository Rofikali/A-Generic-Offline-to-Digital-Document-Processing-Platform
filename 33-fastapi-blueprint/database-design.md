# Database Design Principles

## Rules

Normalize first.

Denormalize only when justified.

---

# Naming

snake_case

---

# Primary Keys

UUID

Preferred

---

# Foreign Keys

Mandatory

Except event store.

---

# Soft Delete

deleted_at

Preferred

---

# Audit Columns

created_at

updated_at

created_by

updated_by

tenant_id

Required everywhere.