# Authentication Strategy

## Objective

Verify user identity.

---

# Authentication Methods

Phase 1

Email + Password

---

Phase 2

Google Login

Microsoft Login

---

Phase 3

Enterprise SSO

SAML

OIDC

LDAP

---

# Password Policy

Minimum:

12 Characters

Must Include:

Uppercase

Lowercase

Number

Special Character

---

# Session Management

JWT Access Token

Short Lifetime

15 Minutes

---

Refresh Token

7 Days

---

# Multi-Factor Authentication

Required For:

Administrators

Auditors

Enterprise Accounts

---

# Account Protection

Failed Login Attempts:

5

Lock Duration:

30 Minutes

---

# Password Storage

Never store plaintext.

Use:

Argon2

or

bcrypt
