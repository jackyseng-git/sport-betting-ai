# Testing Rules

Every new feature must include tests whenever applicable.

---

# Unit Tests

Test:

- Happy path
- Edge cases
- Invalid inputs
- Exceptions

---

# Integration Tests

Create integration tests when:

- Database interaction exists
- REST endpoints are created
- Multiple services collaborate

---

# Isolation

Unit tests must not depend on:

- Internet
- Real databases
- External APIs

Mock external dependencies.

---

# Regression

Every bug fix should include a regression test.

---

# Quality

Tests should be:

- Independent
- Deterministic
- Fast
- Readable