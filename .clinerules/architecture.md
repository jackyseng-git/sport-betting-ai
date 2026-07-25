# Architecture Rules

## Purpose

Define the architectural principles of the project.

The goal is to maintain:

- clear responsibilities
- low coupling
- high cohesion
- scalability
- maintainability


---

# General Architecture

The system follows a modular architecture.

Each module must have:

- clear responsibility
- explicit dependencies
- public interfaces


A module must not access another module internal implementation directly.


---

# Dependency Direction

Dependencies must always point inward.


Allowed:


Controller

↓

Application Service

↓

Domain Logic

↓

Infrastructure


Forbidden:

Repository calling Controller.

Service depending on Frontend.

Database depending on Business Logic.


---

# Separation of Concerns

Each layer has a specific responsibility.


## Presentation Layer

Responsible for:

- HTTP communication
- Input validation
- Response formatting


Must not contain:

- Business rules
- Database logic


---

## Application Layer

Responsible for:

- Use cases
- Orchestration
- Transactions


---

## Domain Layer

Responsible for:

- Business rules
- Calculations
- Domain models


Must remain independent from frameworks when possible.


---

## Infrastructure Layer

Responsible for:

- Database
- External APIs
- Messaging
- File systems


---

# External Services

External providers must always be isolated.

Never directly call external APIs from business services.


Use:

Interface

↓

Adapter

↓

External Provider


Example:


OddsProvider

↓

Bet365Adapter

↓

External API


---

# New Technology

Before adding a new technology:

Explain:

- Why it is needed
- Alternatives considered
- Long-term impact


Never add dependencies unnecessarily.