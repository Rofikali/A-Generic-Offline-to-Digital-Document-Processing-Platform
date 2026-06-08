# User Stories

## Epic 1: Document Upload

### US-001

As an Operator,

I want to upload a student's admission form,

So that I do not need to manually enter all information.

Acceptance Criteria:

* Upload image.
* Upload PDF.
* Upload multiple files.
* File validation occurs.

---

### US-002

As an Operator,

I want to see upload status,

So that I know whether processing has started.

Acceptance Criteria:

* Upload success indicator.
* Upload failure indicator.
* Retry option.

---

# Epic 2: OCR Processing

### US-003

As an Operator,

I want the system to extract text automatically,

So that I save time.

Acceptance Criteria:

* OCR begins automatically.
* Processing status visible.
* Confidence score displayed.

---

### US-004

As an Administrator,

I want OCR failures highlighted,

So that manual review can occur.

Acceptance Criteria:

* Failed documents flagged.
* Failure reasons recorded.

---

# Epic 3: Data Extraction

### US-005

As an Operator,

I want student details extracted automatically,

So that manual typing is reduced.

Acceptance Criteria:

* Name extracted.
* DOB extracted.
* Address extracted.
* Mobile extracted.

---

### US-006

As a Reviewer,

I want extracted fields highlighted,

So that verification is easier.

Acceptance Criteria:

* Original image visible.
* Extracted value visible.
* Confidence score shown.

---

# Epic 4: Validation

### US-007

As a Reviewer,

I want invalid data flagged,

So that incorrect records are not approved.

Acceptance Criteria:

* Invalid phone number warning.
* Invalid PIN warning.
* Missing field warning.

---

### US-008

As a Reviewer,

I want duplicate students detected,

So that duplicate admissions are prevented.

Acceptance Criteria:

* Duplicate matching.
* Similarity score.
* Merge recommendation.

---

# Epic 5: Approval Workflow

### US-009

As a Reviewer,

I want to approve records,

So that they become official.

Acceptance Criteria:

* Approve button.
* Approval timestamp.
* Approval history.

---

### US-010

As a Reviewer,

I want to reject records,

So that corrections can be made.

Acceptance Criteria:

* Rejection reason mandatory.
* Rework queue generated.

---

# Epic 6: Reporting

### US-011

As a Principal,

I want admission statistics,

So that I can make decisions.

Acceptance Criteria:

* Total admissions.
* Class-wise distribution.
* Gender distribution.

---

### US-012

As an Auditor,

I want audit reports,

So that compliance can be verified.

Acceptance Criteria:

* User actions tracked.
* Changes tracked.
* Export available.

---

# Epic 7: Integrations

### US-013

As an Administrator,

I want data exported to AppSheet,

So that existing workflows continue.

Acceptance Criteria:

* Sync successful.
* Error logging.
* Retry support.

---

# Epic 8: SaaS

### US-014

As a School Owner,

I want multiple schools managed,

So that one account controls all institutions.

Acceptance Criteria:

* Tenant isolation.
* School switching.
* Usage tracking.
