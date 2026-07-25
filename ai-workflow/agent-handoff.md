# Agent Handoff Rules


## General Rule

An agent can only start after receiving validated input from previous agents.


---

# Product Owner → Architect


Provides:

- business requirements
- user stories
- acceptance criteria
- priorities


---

# Architect → Database Engineer


Provides:

- domain objects
- architecture boundaries
- expected data flows
- scalability requirements


---

# Database Engineer → Backend Engineer


Provides:

- database schema
- tables
- relationships
- constraints
- migrations


---

# Database Engineer → Data Engineer


Provides:

- storage format
- required fields
- historical data strategy


---

# Backend Engineer → Frontend Engineer


Provides:

- API endpoints
- DTO definitions
- response formats
- error formats


---

# Data Engineer → ML Engineer


Provides:

- datasets
- available features
- data quality report


---

# ML Engineer → Backend Engineer


Provides:

- prediction interface
- model inputs
- model outputs


---

# DevOps Engineer → All Agents


Provides:

- environments
- deployment rules
- configuration standards


---

# QA Engineer → All Agents


Provides:

- test results
- bugs
- regression reports


---

# Security Engineer → All Agents


Provides:

- security findings
- remediation actions


---

# Reviewer → Team


Provides:

- approval
- required changes