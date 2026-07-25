# Sport Betting Decision AI

## Description
This project is a system designed to assist decision-making for sports betting. It uses data from various sources to calculate probabilities of victory, confidence levels, risks, and value bets.

## Prerequisites
- Java 21
- Maven
- PostgreSQL
- Docker
- Docker Compose

## Setup

### Step 1: Clone the repository
```bash
git clone https://github.com/your-repo/sport-betting-ai.git
cd sport-betting-ai
```

### Step 2: Build the project
```bash
mvn clean install
```

### Step 3: Start services with Docker Compose
```bash
docker-compose up -d
```

## Running the Application
Once everything is set up, you can access the application at `http://localhost:8080`.

## Database Configuration
The database configuration in `application.yml`:
- URL: `jdbc:postgresql://localhost:5432/sportbettingai`
- Username: `sportbettingai`
- Password: `sportbettingai`

## Contribute
Feel free to contribute by opening issues or pull requests.