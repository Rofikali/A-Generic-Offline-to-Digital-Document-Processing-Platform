# Domain Events

## Purpose

Represent meaningful business events.

Past tense.

Immutable.

---

# StudentCreated

Occurs when a student is created.

---

# StudentUpdated

Occurs when student information changes.

---

# StudentArchived

Occurs when student becomes inactive.

---

# DocumentUploaded

Occurs after upload succeeds.

---

# OCRCompleted

Occurs after OCR processing.

---

# ExtractionCompleted

Occurs after extraction.

---

# ValidationPassed

Occurs when validation succeeds.

---

# ValidationFailed

Occurs when validation fails.

---

# WorkflowStarted

Occurs when workflow begins.

---

# TaskAssigned

Occurs when task assigned.

---

# DocumentApproved

Occurs after approval.

---

# DocumentRejected

Occurs after rejection.

---

# Event Schema

event_id

event_type

tenant_id

timestamp

correlation_id

payload