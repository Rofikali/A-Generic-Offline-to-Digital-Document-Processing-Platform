# Aggregate Design

## Tenant Aggregate

Tenant

TenantSettings

TenantPlan

TenantUsers

---

Aggregate Root

Tenant

---

## Student Aggregate

Student

Guardian

Address

Enrollment

---

Aggregate Root

Student

---

## Document Aggregate

Document

DocumentVersion

DocumentMetadata

OCRResult

ExtractionResult

ValidationResult

---

Aggregate Root

Document

---

## Workflow Aggregate

Workflow

Task

Approval

Escalation

---

Aggregate Root

Workflow

---

Rule

External systems communicate through aggregate roots only.