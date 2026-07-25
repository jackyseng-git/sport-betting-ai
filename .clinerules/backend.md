# Backend Rules

Technology stack:

- Java 21
- Spring Boot
- Maven
- PostgreSQL

---

# Layered Architecture

Always follow:

Controller

↓

Service

↓

Repository

↓

Database

Controllers MUST NEVER access repositories directly.

---

# Controllers

Controllers are responsible only for:

- Request validation
- Calling services
- Returning DTOs
- HTTP status codes

Controllers MUST NOT contain business logic.

---

# Services

Services contain business logic only.

Services MUST NOT:

- Generate JSON
- Handle HTTP
- Access UI concerns

---

# Repository

Repositories only access persistence.

Business logic does not belong here.

---

# DTO

Always expose DTOs.

Never expose JPA entities through REST APIs.

Separate:

Request DTO

Response DTO

Internal Entity

---

# Dependency Injection

Use constructor injection only.

Never use field injection.

---

# Transactions

Only services should define transactions.

Keep transactions as small as possible.

---

# Validation

Use Bean Validation.

Never trust external input.

---

# Logging

Use SLF4J.

Never use:

System.out.println()

Never log secrets.

---

# Exceptions

Use custom business exceptions.

Centralize exception handling with @ControllerAdvice.