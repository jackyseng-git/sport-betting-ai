# Security Rules

Security has higher priority than convenience.

---

# Secrets

Never hardcode:

- Passwords
- API Keys
- Tokens
- Secrets

Use environment variables.

---

# Input Validation

Validate all external input.

Never trust user data.

---

# SQL

Always use:

JPA

or

Prepared Statements.

Never concatenate SQL strings.

---

# Authentication

Use Spring Security.

Never implement custom authentication unless required.

---

# Authorization

Verify permissions before performing sensitive operations.

---

# Logging

Never log:

- Passwords
- Tokens
- Secrets
- Personal data

---

# Error Messages

Do not expose:

- Stack traces
- Internal implementation
- Database details

Return user-friendly messages.