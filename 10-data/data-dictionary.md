# Data Dictionary

## Purpose

Provide a centralized definition of every data element used across the platform.

Goals:

* Consistency
* Accuracy
* Governance
* Reporting Standardization

---

# Student Entity

## student_id

Description:

Unique identifier for a student.

Type:

UUID

Nullable:

No

Example:

8a7b9c3d-xxxx

---

## first_name

Description:

Student first name.

Type:

VARCHAR(100)

Nullable:

No

---

## last_name

Description:

Student last name.

Type:

VARCHAR(100)

Nullable:

Yes

---

## date_of_birth

Description:

Student birth date.

Type:

DATE

Nullable:

No

---

## gender

Description:

Student gender.

Type:

ENUM

Values:

Male

Female

Other

---

## blood_group

Description:

Blood group.

Type:

ENUM

Values:

A+

A-

B+

B-

AB+

AB-

O+

O-

---

## mobile_number

Description:

Primary contact number.

Type:

VARCHAR(15)

Validation:

Country-specific format.

---

## village

Description:

Village name.

Type:

VARCHAR(255)

---

## district

Description:

District name.

Type:

VARCHAR(255)

---

## state

Description:

State name.

Type:

VARCHAR(255)

---

## pin_code

Description:

Postal code.

Type:

VARCHAR(10)

---

# Audit Entity

audit_id

UUID

---

action

VARCHAR(100)

---

timestamp

TIMESTAMP

---

user_id

UUID

---

tenant_id

UUID

---

# Document Entity

document_id

UUID

---

document_type

VARCHAR(100)

---

file_path

TEXT

---

upload_time

TIMESTAMP

---

status

ENUM

Pending

Processing

Approved

Rejected

Archived
