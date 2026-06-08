# Service Boundaries

## Goal

Prevent tightly coupled systems.

Each service owns its data.

---

# Document Service

Owns:

Documents

Versions

Metadata

Storage References

---

# OCR Service

Owns:

OCR Results

Confidence Scores

Language Detection

---

# Extraction Service

Owns:

Extraction Rules

Field Mapping

Normalization

---

# Validation Service

Owns:

Validation Rules

Duplicate Detection

Business Constraints

---

# Workflow Service

Owns:

Approvals

Tasks

Assignments

Escalations

---

# Notification Service

Owns:

Templates

Channels

Delivery Status

---

# Analytics Service

Owns:

Aggregations

Reports

Metrics

KPIs

---

# Golden Rule

No service directly modifies another service's database.

Communication must occur through:

API

Event

Message Queue
