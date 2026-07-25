# System Architecture


## Overview


The system follows a modular architecture.


Main modules:


## Backend API


Responsibilities:

- authentication
- business logic
- REST API
- orchestration


Technology:

Spring Boot


---

## Data Module


Responsibilities:

- collect external data
- normalize information
- update database


---

## Prediction Engine


Responsibilities:

- calculate probabilities
- execute models
- evaluate confidence


---

## Database Layer


Technology:

PostgreSQL


Responsibilities:

- persistent storage
- historical data
- model results


---

## Frontend


Technology:

Next.js


Responsibilities:

- dashboard
- visualization
- user interaction


---

## Infrastructure


Docker based.


Components:

- backend container
- frontend container
- database container
- monitoring services


---

## Data Flow


External APIs

↓

Data Collectors

↓

Database

↓

Prediction Engine

↓

Backend API

↓

Frontend Dashboard