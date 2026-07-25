# Documentation Rules


## Purpose

Documentation is part of the software.

Code without documentation is incomplete.


---

# Required Documentation


Every major feature must include:


- Purpose
- Design decision
- Usage
- Limitations
- Examples


---

# Architecture Documentation


Architectural decisions must be documented using ADR.


Format:


# ADR-XXX Title


## Context

Why this decision was needed.


## Decision

What was chosen.


## Alternatives

Other options considered.


## Consequences

Benefits and drawbacks.


---

# Code Documentation


Document:

- Complex algorithms
- Business rules
- Non-obvious decisions


Do not document obvious code.


Bad:

```java
// increment counter
counter++;