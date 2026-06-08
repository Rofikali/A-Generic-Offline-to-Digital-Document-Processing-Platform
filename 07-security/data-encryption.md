# Data Encryption Strategy

## Objective

Protect sensitive information.

---

# Data In Transit

Use:

TLS 1.3

HTTPS Only

---

# Data At Rest

Encrypt:

Databases

Backups

Object Storage

Logs

---

# Encryption Standards

AES-256

Preferred Standard

---

# Sensitive Data

Student Names

Mobile Numbers

Addresses

KYC Data

Financial Data

Audit Records

---

# Key Management

Use:

Cloud KMS

or

HashiCorp Vault

---

# Forbidden

Hardcoded Keys

Shared Credentials

Plaintext Secrets

---

# Rotation Policy

Encryption Keys:

Every 90 Days

Access Tokens:

Every 15 Minutes

Refresh Tokens:

Every 7 Days
