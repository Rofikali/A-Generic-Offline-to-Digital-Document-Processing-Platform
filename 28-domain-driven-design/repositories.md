# Repository Pattern

## Purpose

Abstract persistence.

---

# Student Repository

Methods

save()

get_by_id()

find()

delete()

exists()

---

# Document Repository

Methods

save()

get_by_id()

find_pending()

find_by_status()

---

# Workflow Repository

Methods

save()

get_active()

get_by_id()

---

# Rules

Repositories return aggregates.

Repositories do not contain business logic.

Repositories hide database implementation.