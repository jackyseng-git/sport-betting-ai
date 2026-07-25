# Database Design


## Purpose

Store sports data required for analysis and prediction.


---

# Main Tables


## players


Stores player information.


Fields:

- id
- name
- ranking
- country


---

## tournaments


Fields:

- id
- name
- category
- surface


---

## matches


Fields:

- id
- tournament_id
- player_a_id
- player_b_id
- match_date
- winner_id


---

## player_statistics


Stores historical statistics.


Fields:

- player_id
- matches_played
- wins
- losses
- surface


---

## odds_history


Stores market evolution.


Fields:

- match_id
- bookmaker
- odd_value
- timestamp


---

## predictions


Stores AI outputs.


Fields:

- match_id
- probability
- confidence
- model_version


---

# Migration Strategy

All changes use Flyway.

Example:

V1__create_players.sql

V2__create_matches.sql