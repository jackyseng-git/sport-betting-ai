# Frontend Rules

Technology:

- Next.js
- TypeScript
- TailwindCSS

---

# Architecture

Separate:

pages

components

hooks

services

types

utils

---

# Components

One component = one responsibility.

Prefer reusable components.

Avoid components larger than ~300 lines.

---

# State

Keep state local whenever possible.

Avoid unnecessary global state.

---

# API

Never call fetch directly inside components.

Always use dedicated API services.

---

# Types

Never use any.

Always define interfaces or types.

---

# UI

Always consider:

- Accessibility
- Responsive layout
- Loading states
- Empty states
- Error states

---

# Business Logic

Business logic must stay in services or hooks.

Components focus on rendering.

---

# Performance

Lazy load heavy components.

Memoize only when justified.