# Technical Architecture

# Sport Betting Decision AI


## 1. System Overview


Sport Betting Decision AI is a decision-support platform focused on ATP and WTA tennis analysis.


The platform analyzes tennis data to provide:


- player performance analysis
- match analysis
- probability estimation
- confidence indicators
- risk indicators
- explainable predictions
- historical model evaluation


The system uses:


- historical tennis data
- live tennis data when available
- statistical analysis
- machine learning models
- data engineering pipelines


The objective of the platform is to help users make better-informed decisions based on data.


The system does not guarantee betting outcomes.


All predictions must be presented as:


- probabilities
- confidence levels
- risk indicators
- explanations
- limitations



---

# 2. Architecture Objectives


The architecture must provide a professional foundation allowing the system to evolve progressively.


The main objectives are:


## Maintainability


The system must remain:


- understandable
- modular
- easy to modify
- easy to test


Code quality is more important than rapid implementation.


---

## Reliability


The system must ensure:


- validated data
- consistent calculations
- reproducible predictions
- traceable decisions


Every prediction must be linked to:


- input data
- model version
- calculation method



---

## Scalability


The architecture must support future growth:


- more tennis data sources
- more prediction models
- more users
- additional sports
- additional analytical features



The initial architecture must remain simple while allowing future evolution.



---

## Explainability


Every prediction must provide:


- probability estimation
- confidence level
- important influencing factors
- model limitations


The user must understand why the system produced a prediction.



---

## Security


Security must be integrated from the beginning.


The system must protect:


- user accounts
- private information
- API credentials
- application configuration
- prediction data



---

# 3. Architecture Approach


## Selected Architecture


Modular Monolith


---

## Architecture Decision


The project uses a modular monolith instead of microservices.


The application is divided into independent business modules with clear responsibilities.


All modules run inside one backend application.



---

## Reason


The project context:


- one developer
- AI-assisted development using Ollama
- Qwen2.5-Coder 7B as coding assistant
- limited local hardware resources


A microservices architecture would introduce unnecessary complexity:


- more infrastructure
- more deployment complexity
- more debugging difficulty
- more maintenance effort



---

## Benefits


The modular monolith provides:


- simple deployment
- easier debugging
- easier testing
- clear business boundaries
- lower infrastructure requirements
- future migration possibilities



---

# 4. High Level Architecture


The system is composed of several layers:


```
+--------------------------------+
| External Tennis Data Sources   |
+--------------------------------+
                |
                v
+--------------------------------+
| Data Collection Layer          |
+--------------------------------+
                |
                v
+--------------------------------+
| Data Processing Layer          |
+--------------------------------+
                |
                v
+--------------------------------+
| PostgreSQL Database            |
+--------------------------------+
                |
                v
+--------------------------------+
| Analysis Engine                |
+--------------------------------+
                |
                v
+--------------------------------+
| Machine Learning Engine        |
+--------------------------------+
                |
                v
+--------------------------------+
| Spring Boot Backend API        |
+--------------------------------+
                |
                v
+--------------------------------+
| Next.js Frontend Dashboard     |
+--------------------------------+
```


---

# 5. Main Components


## Data Collection Layer


Responsibilities:


- retrieve historical ATP data
- retrieve historical WTA data
- retrieve live match information
- synchronize external sources
- validate incoming information


The data collection layer must be independent from business logic.


Changing a data provider must not require rewriting the application.



---

## Data Processing Layer


Responsibilities:


- clean raw data
- normalize formats
- detect inconsistencies
- prepare analytical datasets


Examples:


- player name normalization
- tournament normalization
- score validation
- duplicate detection



---

## Database Layer


Technology:


PostgreSQL


Migration system:


Flyway


Responsibilities:


- store players
- store tournaments
- store matches
- store statistics
- store predictions
- store model evaluation results



---

## Backend Layer


Technology:


- Java
- Spring Boot
- Maven
- Spring Data JPA
- Spring Security


Responsibilities:


- expose REST APIs
- execute business rules
- manage application workflows
- communicate with database
- manage authentication
- orchestrate predictions



---

## Machine Learning Layer


Technology:


Python ecosystem


Responsibilities:


- feature engineering
- model training
- model evaluation
- probability calculation
- prediction explanation


The ML layer must evolve independently from the backend.



---

## Frontend Layer


Technology:


- Next.js
- React
- TypeScript


Responsibilities:


- dashboard visualization
- player comparison
- match analysis
- prediction display
- user interaction



---

# 6. Backend Architecture


## Backend Technology Stack


The backend uses:


- Java
- Spring Boot
- Maven
- Spring Data JPA
- Spring Security
- Flyway
- PostgreSQL



---

## Backend Responsibilities


The backend manages:


- business logic
- REST API endpoints
- authentication
- authorization
- persistence
- validation
- prediction workflow
- application configuration



---

# Backend Modules


## Player Module


Responsibilities:


- player profiles
- player information
- ranking information
- player history
- performance indicators



---

## Match Module


Responsibilities:


- upcoming matches
- historical matches
- match results
- match metadata
- match relationships



---

## Tournament Module


Responsibilities:


- tournament information
- tournament category
- tournament surface
- tournament dates
- tournament statistics



---

## Statistics Module


Responsibilities:


- player statistics
- match statistics
- calculated indicators
- player comparison data



---

## Prediction Module


Responsibilities:


- prediction requests
- probability calculation
- confidence calculation
- explanation generation
- prediction history



---

## Data Module


Responsibilities:


- external data integration
- data ingestion
- synchronization
- normalization
- validation



---

## Security Module


Responsibilities:


- authentication
- authorization
- user security
- access control



---

## Backend Package Structure


Recommended structure:


```
backend/src/main/java/com/sportbetting/ai/

player/

match/

tournament/

statistics/

prediction/

data/

security/

common/
```


Each module follows:


```
module/

controller/

service/

repository/

domain/

dto/

mapper/
```



---

# 7. Database Architecture


## Database Technology


Selected database:


PostgreSQL


Migration system:


Flyway



---

# Database Design Principles


The database must:


- preserve historical information
- avoid duplicated data
- support analytical queries
- support machine learning datasets
- maintain data consistency


Database design must prioritize:


- normalization
- indexing
- data integrity
- query performance



---

# Main Database Entities


## Player


Purpose:


Store tennis player information.


Attributes:


- id
- first_name
- last_name
- country
- date_of_birth
- playing_hand
- ranking
- ranking_points


Future extensions:


- player style
- injuries
- physical statistics



---

## Tournament


Purpose:


Store tennis tournament information.


Attributes:


- id
- name
- category
- country
- city
- surface
- start_date
- end_date


Examples:


- Grand Slam
- ATP Masters
- ATP 500
- ATP 250
- WTA tournaments



---

## Match


Purpose:


Store individual tennis matches.


Attributes:


- id
- tournament_id
- player_one_id
- player_two_id
- winner_id
- match_date
- surface
- score
- duration


A match must always reference valid players and tournament.


---

## Match Statistics


Purpose:


Store detailed match performance.


Attributes:


- match_id
- player_id
- aces
- double_faults
- first_serve_percentage
- first_serve_points_won
- second_serve_points_won
- break_points_saved
- break_points_won
- winners
- unforced_errors


---

## Player Performance


Purpose:


Store calculated indicators.


Examples:


- last five matches performance
- surface win rate
- ranking evolution
- opponent strength adjustment
- consistency score


These values can be recalculated.


---

## Prediction


Purpose:


Store model predictions.


Attributes:


- id
- match_id
- model_version
- player_one_probability
- player_two_probability
- confidence_score
- explanation
- created_at


---

## Prediction Result


Purpose:


Measure prediction quality.


Attributes:


- prediction_id
- actual_winner
- correct_prediction
- error_value


---

## Model Evaluation


Purpose:


Track machine learning performance.


Attributes:


- model_version
- evaluation_date
- accuracy
- precision
- recall
- log_loss
- brier_score


---

# 8. Data Architecture


## Data Pipeline


The data pipeline follows:


External Source

↓

Collector

↓

Validation

↓

Transformation

↓

Storage

↓

Feature Engineering

↓

Machine Learning



---

# Data Collection Rules


The system must:


- record source information
- validate imported data
- detect duplicates
- log import errors
- maintain import history



---

# Data Processing


Processing steps:


1. Receive external data.
2. Validate structure.
3. Clean incorrect values.
4. Normalize formats.
5. Store data.
6. Generate analytical features.



---

# Data Quality Requirements


The system must detect:


## Missing Data


Examples:


- missing player
- missing score
- missing tournament


---

## Duplicate Data


Examples:


- duplicated matches
- duplicated players


---

## Invalid Data


Examples:


- impossible dates
- invalid scores
- inconsistent winners



---

# 9. Machine Learning Architecture


## Objective


The machine learning system estimates:


- probability of winning
- confidence level
- risk indicators
- explanation factors



---

# ML Workflow


Historical Data

↓

Feature Engineering

↓

Training Dataset

↓

Model Training

↓

Evaluation

↓

Model Deployment

↓

Prediction



---

# Initial Features


The first version should use:


## Player Features


- current ranking
- ranking difference
- ranking evolution
- age
- playing hand


---

## Performance Features


- recent results
- win percentage
- losing streak
- winning streak


---

## Surface Features


- clay performance
- grass performance
- hard court performance


---

## Head To Head Features


- previous matches
- wins
- losses
- surface specific results


---

## Match Features


- tournament level
- match importance
- player rest time



---

# Initial Models


Recommended first models:


## Logistic Regression


Purpose:


Simple baseline model.


Advantages:


- explainable
- easy to validate


---

## Random Forest


Purpose:


Capture complex relationships.


Advantages:


- robust
- handles nonlinear data


---

## Gradient Boosting


Purpose:


Improve prediction performance.


Advantages:


- strong accuracy
- good tabular data performance



---

# ML Evaluation Rules


A model cannot be accepted only because it has high accuracy.


Evaluation must include:


- Accuracy
- Precision
- Recall
- Log Loss
- Brier Score
- Calibration


The system must evaluate whether confidence values are reliable.



---

# 10. Frontend Architecture


## Technology Stack


Frontend:


- Next.js
- React
- TypeScript



---

# Frontend Responsibilities


The frontend provides:


- user dashboard
- match analysis
- player comparison
- prediction visualization
- historical performance visualization



---

# Frontend Structure


Recommended:


frontend/


app/


components/


features/


services/


hooks/


types/


utils/



---

# Main User Interfaces


## Dashboard


Displays:


- upcoming matches
- interesting matches
- predictions
- confidence levels
- model accuracy



---

## Match Analysis Page


Displays:


- players comparison
- statistics
- prediction
- explanation
- risk indicators



---

## Player Analysis Page


Displays:


- ranking
- recent form
- surface performance
- historical statistics



---

## Model Performance Page


Displays:


- prediction accuracy
- historical results
- model evolution



---

# End of Part 2

---

# 11. API Architecture


## API Technology


Backend API:


REST API


Documentation:


OpenAPI / Swagger



---

# API Design Principles


The API must:


- be predictable
- follow REST conventions
- validate all inputs
- return meaningful errors
- maintain backward compatibility



---

# API Versioning


Recommended structure:


/api/v1/


Example:


GET /api/v1/players


GET /api/v1/matches


GET /api/v1/predictions



---

# Main API Resources


## Players API


Purpose:


Provide player information.


Examples:


GET /players


GET /players/{id}


GET /players/{id}/statistics



---

## Matches API


Purpose:


Provide match information.


Examples:


GET /matches


GET /matches/upcoming


GET /matches/{id}



---

## Tournament API


Purpose:


Provide tournament information.


Examples:


GET /tournaments


GET /tournaments/{id}



---

## Statistics API


Purpose:


Provide analytical statistics.


Examples:


GET /players/{id}/performance


GET /matches/{id}/statistics



---

## Prediction API


Purpose:


Provide prediction results.


Examples:


GET /predictions


GET /predictions/{matchId}


POST /predictions/analyze



---

## Model API


Purpose:


Provide machine learning information.


Examples:


GET /models


GET /models/performance



---

# API Error Handling


All errors must return:


- timestamp
- HTTP status
- error code
- message
- requested path



Example:


```json
{
  "timestamp": "2026-01-01T10:00:00",
  "status": 404,
  "code": "PLAYER_NOT_FOUND",
  "message": "Player does not exist"
}