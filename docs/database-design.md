# Database Design

# Sport Betting Decision AI


## 1. Database Overview


The database is the foundation of Sport Betting Decision AI.

Its objective is to store, organize and provide reliable data for:


- ATP and WTA historical analysis
- player performance analysis
- match analysis
- machine learning feature generation
- prediction storage
- model evaluation


The database must support both:


- historical data
- future real-time data integration


The database must prioritize:


- data integrity
- consistency
- traceability
- performance
- maintainability



---

# 2. Database Technology


## Selected Database


PostgreSQL


## Migration Tool


Flyway



---

# 3. Database Design Principles


## Data Integrity


The database must guarantee:


- valid relationships
- consistent data
- controlled modifications
- no orphan records



---

## Historical Data Preservation


Historical tennis data must never be overwritten incorrectly.


The system must preserve:


- past rankings
- past matches
- past statistics
- previous predictions
- model versions



---

## Normalization


The database should follow relational database principles.


Avoid:


- duplicated information
- inconsistent values
- unnecessary data repetition



---

## Performance


The database must support:


- player searches
- match analysis
- statistical calculations
- machine learning dataset generation



Performance will be improved through:


- indexes
- optimized queries
- appropriate relationships



---

## Machine Learning Compatibility


The database must allow:


- feature extraction
- dataset creation
- model evaluation
- prediction tracking



---

# 4. Main Database Domains


The database is divided into:


```
Player Domain

Tournament Domain

Match Domain

Statistics Domain

Prediction Domain

Machine Learning Domain

System Domain
```


---

# 5. Entity Relationship Overview


Main relationships:


```
Player

  |

  |

Match

  |

Tournament


Match

  |

Match Statistics


Player

  |

Player Performance


Match

  |

Prediction

  |

Model Version
```


---

# 6. Player Domain


## Table: players


Purpose:


Stores tennis player information.


Columns:


| Column | Type | Description |
|-|-|-|
| id | BIGSERIAL | Primary key |
| first_name | VARCHAR | Player first name |
| last_name | VARCHAR | Player last name |
| country_code | VARCHAR | Country identifier |
| date_of_birth | DATE | Birth date |
| playing_hand | VARCHAR | Right or left handed |
| height_cm | INTEGER | Player height |
| created_at | TIMESTAMP | Creation date |
| updated_at | TIMESTAMP | Last update date |



Indexes:


- last_name
- country_code



---

# Table: player_rankings


Purpose:


Stores ranking history.


Columns:


| Column | Type | Description |
|-|-|-|
| id | BIGSERIAL | Primary key |
| player_id | BIGINT | Foreign key |
| ranking_date | DATE | Ranking date |
| ranking_position | INTEGER | ATP/WTA position |
| ranking_points | INTEGER | Ranking points |
| created_at | TIMESTAMP | Creation date |



Relationships:


players 1 ---- N player_rankings



Indexes:


- player_id
- ranking_date



---

# 7. Tournament Domain


## Table: tournaments


Purpose:


Stores tournament information.


Columns:


| Column | Type | Description |
|-|-|-|
| id | BIGSERIAL | Primary key |
| name | VARCHAR | Tournament name |
| category | VARCHAR | Grand Slam, ATP500, etc |
| country | VARCHAR | Country |
| city | VARCHAR | Location |
| surface | VARCHAR | Clay, Grass, Hard |
| created_at | TIMESTAMP | Creation date |



Indexes:


- name
- category
- surface



---

# 8. Match Domain


## Table: matches


Purpose:


Stores tennis matches.


Columns:


| Column | Type | Description |
|-|-|-|
| id | BIGSERIAL | Primary key |
| tournament_id | BIGINT | Foreign key |
| player_one_id | BIGINT | Foreign key |
| player_two_id | BIGINT | Foreign key |
| winner_id | BIGINT | Winner |
| match_date | DATE | Match date |
| round_name | VARCHAR | Tournament round |
| score | VARCHAR | Final score |
| duration_minutes | INTEGER | Match duration |
| status | VARCHAR | Scheduled/Finished |
| created_at | TIMESTAMP | Creation date |



Relationships:


tournaments 1 ---- N matches


players 1 ---- N matches


Indexes:


- match_date
- tournament_id
- winner_id



---

# 9. Match Statistics Domain


## Table: match_statistics


Purpose:


Stores detailed match performance.


Columns:


| Column | Type | Description |
|-|-|-|
| id | BIGSERIAL | Primary key |
| match_id | BIGINT | Match reference |
| player_id | BIGINT | Player reference |
| aces | INTEGER | Number of aces |
| double_faults | INTEGER | Double faults |
| first_serve_percentage | DECIMAL | First serve percentage |
| first_serve_points_won | INTEGER | Points won |
| second_serve_points_won | INTEGER | Points won |
| break_points_saved | INTEGER | Break points saved |
| break_points_won | INTEGER | Break points converted |
| winners | INTEGER | Winners |
| unforced_errors | INTEGER | Errors |



Relationships:


matches 1 ---- N match_statistics


players 1 ---- N match_statistics



Indexes:


- match_id
- player_id



---

# 10. Player Performance Domain


## Table: player_performance


Purpose:


Stores calculated player indicators.


These values are generated from historical data.


Columns:


| Column | Type | Description |
|-|-|-|
| id | BIGSERIAL | Primary key |
| player_id | BIGINT | Player reference |
| calculation_date | DATE | Calculation date |
| matches_analyzed | INTEGER | Number of matches |
| win_rate | DECIMAL | Win percentage |
| recent_form_score | DECIMAL | Recent performance |
| surface_win_rate | DECIMAL | Surface performance |
| consistency_score | DECIMAL | Stability indicator |
| created_at | TIMESTAMP | Creation date |



---

# 11. Head To Head Domain


## Table: player_head_to_head


Purpose:


Stores player comparison history.


Columns:


| Column | Type | Description |
|-|-|-|
| id | BIGSERIAL | Primary key |
| player_one_id | BIGINT | Player |
| player_two_id | BIGINT | Opponent |
| matches_played | INTEGER | Total matches |
| player_one_wins | INTEGER | Wins |
| player_two_wins | INTEGER | Wins |
| last_match_date | DATE | Last meeting |



Purpose:


Allows prediction models to use historical rivalry data.



---

# 12. Prediction Domain


## Table: predictions


Purpose:


Stores generated predictions.


Columns:


| Column | Type | Description |
|-|-|-|
| id | BIGSERIAL | Primary key |
| match_id | BIGINT | Match reference |
| model_version_id | BIGINT | Model used |
| player_one_probability | DECIMAL | Winning probability |
| player_two_probability | DECIMAL | Winning probability |
| confidence_score | DECIMAL | Confidence |
| explanation | TEXT | Prediction explanation |
| created_at | TIMESTAMP | Creation date |



Relationships:


matches 1 ---- N predictions


---

# 13. Machine Learning Domain


## Table: ml_models


Purpose:


Stores machine learning model versions.


Columns:


| Column | Type | Description |
|-|-|-|
| id | BIGSERIAL | Primary key |
| name | VARCHAR | Model name |
| version | VARCHAR | Version |
| algorithm | VARCHAR | Algorithm |
| training_date | DATE | Training date |
| description | TEXT | Description |



---

## Table: model_evaluations


Purpose:


Stores model performance.


Columns:


| Column | Type | Description |
|-|-|-|
| id | BIGSERIAL | Primary key |
| model_id | BIGINT | Model reference |
| accuracy | DECIMAL | Accuracy |
| precision_score | DECIMAL | Precision |
| recall_score | DECIMAL | Recall |
| log_loss | DECIMAL | Log loss |
| brier_score | DECIMAL | Calibration |
| evaluation_date | DATE | Date |



---

# 14. Data Import Domain


## Table: data_sources


Purpose:


Tracks external providers.


Columns:


| Column | Type | Description |
|-|-|-|
| id | BIGSERIAL | Primary key |
| name | VARCHAR | Source name |
| type | VARCHAR | API/File |
| active | BOOLEAN | Status |
| created_at | TIMESTAMP | Creation date |



---

## Table: data_import_history


Purpose:


Tracks imports.


Columns:


| Column | Type | Description |
|-|-|-|
| id | BIGSERIAL | Primary key |
| source_id | BIGINT | Source |
| import_date | TIMESTAMP | Import date |
| records_processed | INTEGER | Number |
| status | VARCHAR | Result |
| error_message | TEXT | Error details |



---

# 15. Index Strategy


Important indexes:


## Players


- player name
- country


## Matches


- match date
- tournament
- players


## Statistics


- match_id
- player_id


## Predictions


- match_id
- model_version



---

# 16. Machine Learning Dataset Strategy


The ML dataset is generated from:


- players
- rankings
- matches
- statistics
- performance indicators
- head-to-head data


Features must be reproducible.


Each training dataset must record:


- creation date
- source data version
- feature version
- model version



---

# 17. Audit Fields


Important tables should include:


- created_at
- updated_at


Historical tables should never lose important information.



---

# 18. Future Scalability


The database design allows future extensions:


## Additional Sports


Possible future support:


- football
- basketball
- esports



---

## Additional Prediction Types


Possible future predictions:


- match winner
- set winner
- total games
- player performance



---

## Real-Time Data


Future integration:


- live scores
- live statistics
- dynamic prediction updates



---

# 19. Database Development Roadmap


## Phase 1


Create:


- players
- tournaments
- matches



## Phase 2


Add:


- statistics
- rankings
- performance calculations



## Phase 3


Add:


- predictions
- machine learning tables
- evaluation tracking



## Phase 4


Optimize:


- indexes
- performance
- analytics queries



---

# Final Database Principle


The database is the foundation of the Sport Betting Decision AI system.


A reliable prediction system requires:


- reliable data
- clean structure
- historical preservation
- reproducible calculations


Database quality has priority over model complexity.