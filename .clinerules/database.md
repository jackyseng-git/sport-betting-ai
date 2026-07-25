# Database Rules

Database:

PostgreSQL

Migration:

Flyway

---

# Schema Changes

All schema changes MUST go through Flyway.

Never modify an existing migration.

Create a new migration.

---

# Naming

Use snake_case.

Use meaningful names.

Avoid abbreviations.

---

# Constraints

Use:

- Primary Keys
- Foreign Keys
- Unique Constraints
- Check Constraints

Whenever appropriate.

---

# Indexes

Create indexes for:

- Foreign keys
- Search columns
- Sorting columns

Explain non-obvious indexes.

---

# Data Integrity

Never rely only on application validation.

Protect data with database constraints.

---

# Soft Delete

Prefer soft delete for business data.

Use:

deleted_at

or

archived_at

when appropriate.

---

# Performance

Avoid unnecessary joins.

Prevent N+1 query problems.