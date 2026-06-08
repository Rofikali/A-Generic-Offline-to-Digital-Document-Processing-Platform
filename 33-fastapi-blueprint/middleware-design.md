# Middleware Design

## Global Middleware

Request Logging

Correlation IDs

Authentication

Rate Limiting

Tenant Resolution

Audit Logging

---

# Request Flow

Request

↓

Middleware

↓

Authorization

↓

Controller

↓

Application Service

↓

Response

---

# Required Headers

X-Request-ID

X-Tenant-ID

Authorization