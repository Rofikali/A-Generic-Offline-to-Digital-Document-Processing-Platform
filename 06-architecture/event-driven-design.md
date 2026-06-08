# Event Driven Architecture

## Philosophy

Systems communicate through events.

Not direct dependencies.

---

# Benefits

Loose Coupling

Scalability

Reliability

Auditability

Extensibility

---

# Core Events

DocumentUploaded

OCRCompleted

ExtractionCompleted

ValidationCompleted

DocumentApproved

DocumentRejected

UserCreated

TenantCreated

---

# Example Flow

Document Uploaded

↓

DocumentUploaded Event

↓

OCR Service

↓

OCRCompleted Event

↓

Extraction Service

↓

ExtractionCompleted Event

↓

Validation Service

↓

ValidationCompleted Event

↓

Workflow Service

---

# Event Broker

Phase 1

Redis

---

Phase 2

RabbitMQ

---

Phase 5

Kafka

---

# Event Standards

Every event contains:

event_id

event_type

tenant_id

timestamp

correlation_id

payload

---

# Event Storage

All events persisted.

Supports:

Auditing

Reprocessing

Debugging

Compliance
