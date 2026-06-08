# Python Engineering Standards

## Version

Python 3.13+

---

# Package Management

Use:

uv

Never use:

requirements.txt

for dependency management.

---

# Formatting

Use:

ruff

Formatting required before commit.

---

# Type Hints

Mandatory.

Example:

def get_student(student_id: UUID) -> Student:

---

# Docstrings

Mandatory for:

Public classes

Public methods

Services

---

# Exceptions

Never swallow exceptions.

Bad:

try:
pass

Good:

try:
...
except Exception as e:
logger.exception(e)
raise

---

# Logging

Never use print().

Use structured logging.

Required fields:

timestamp

request_id

user_id

service

---

# Testing

Minimum Coverage:

80%

Critical Services:

95%

---

# Async

Use async for:

I/O

Database

Network calls

Do not use async for CPU-bound tasks.

---

# Security

No secrets in source code.

Use:

Environment variables

Secret manager

Vault
