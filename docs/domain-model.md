# Domain Model


## Main Entities


## Player


Represents a professional athlete.


Attributes:

- id
- name
- country
- ranking
- ranking_points


---

## Tournament


Represents a competition.


Attributes:

- id
- name
- category
- surface
- location


---

## Match


Represents a sports event.


Attributes:

- id
- tournament
- player_a
- player_b
- date
- surface
- result


---

## Player Statistics


Historical performance data.


Examples:

- wins
- losses
- serve percentage
- break points
- average match duration


---

## Odds


Represents betting market information.


Attributes:

- bookmaker
- player
- odd_value
- timestamp


---

## Prediction


Represents AI analysis.


Attributes:

- match
- probability_player_a
- probability_player_b
- confidence
- model_version


---

## Recommendation


Represents decision support output.


Attributes:

- prediction
- risk_level
- explanation
- created_at


---

## Relationships


Player

1:N

Match


Tournament

1:N

Match


Match

1:N

Prediction


Prediction

1:1

Recommendation