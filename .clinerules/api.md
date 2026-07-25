# API Rules

Style:

REST

JSON

UTF-8

---

# URL Structure

Use nouns.

Correct:

/api/v1/players

Incorrect:

/api/getPlayers

---

# HTTP Methods

GET

POST

PUT

PATCH

DELETE

Use the correct semantic meaning.

---

# HTTP Status Codes

200 OK

201 Created

204 No Content

400 Bad Request

401 Unauthorized

403 Forbidden

404 Not Found

409 Conflict

422 Unprocessable Entity

500 Internal Server Error

---

# Responses

Responses must be predictable.

Avoid inconsistent JSON structures.

---

# Pagination

Every list endpoint should support:

page

size

sort

---

# Filtering

Filtering must use query parameters.

---

# Versioning

All endpoints should be versioned.

Example:

/api/v1/

---

# Documentation

All endpoints must be documented with OpenAPI.