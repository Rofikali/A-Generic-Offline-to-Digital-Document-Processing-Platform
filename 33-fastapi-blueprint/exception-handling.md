# Exception Handling Strategy

## Objective

Consistent error responses.

---

# Categories

Validation Error

Business Error

Infrastructure Error

Security Error

System Error

---

# Example

{
  "success": false,
  "error": {
    "code": "STUDENT_DUPLICATE",
    "message": "Student already exists"
  }
}

---

# Rules

Never expose stack traces.

Log internal details.

Return user-friendly messages.