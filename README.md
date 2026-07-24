# â SPORT BETTING DECISION AI

> Plateforme d'aide à la décision pour les paris sportifs alimentée par l'IA.

---

## ð Description

Une plateforme professionnelle qui combine import de données sportives, analyse statistique avancée et modèles prédictifs pour aider les utilisateurs à prendre des décisions éclairées sur les paris sportifs.

---

## ð️ Architecture

```
sport-betting-decision-ai/
│
â── backend/                    # API REST — Spring Boot 4 / Java 21 / Maven
│   ├── src/main/java/com/sportbetting/
│   │   ├── config/             # Configurations (Security, DB, CORS, Swagger)
│   │   ├── core/               # Entités métier communes & utilitaires
│   │   │   ├── constants/      # Constantes globales
│   │   │   ├── enums/          # Enums métier (SportType, MarketType, ...)
│   │   │   ├── exceptions/     # Exceptions personnalisées
│   │   │   â── utils/          # Utilitaires partagés
│   │   ├── modules/
│   │   │   ├── auth/           # Authentification & autorisation (JWT, OAuth2)
│   │   │   │   ├── controller/
│   │   │   │   ├── service/
│   │   │   │   ├── repository/
│   │   │   │   ├── model/
│   │   │   │   â── dto/
│   │   │   ├── sport-data/     # Import & gestion des données sportives
│   │   │   │   ├── controller/
│   │   │   │   ├── service/    # Importeurs, parsers, normalisateurs
│   │   │   │   ├── repository/
│   │   │   │   ├── model/      # Match, Team, Player, League, Season...
│   │   │   │   â── dto/
│   │   │   ├── odds/           # Gestion des cotes (bookmakers, marchés)
│   │   │   │   ├── controller/
│   │   │   │   ├── service/    # Crawler cotes, comparaison, value bet
│   │   │   │   ├── repository/
│   │   │   │   ├── model/      # Odds, Market, Bookmaker, BetSlip...
│   │   │   │   â── dto/
│   │   │   ├── analytics/      # Moteur d'analyse statistique
│   │   │   │   ├── controller/
│   │   │   │   ├── service/    # Calculateurs, agrégateurs, indicateurs
│   │   │   │   ├── repository/
│   │   │   │   ├── model/      # StatMatch, Trend, Indicator...
│   │   │   │   â── dto/
│   │   │   ├── prediction/     # Modèles prédictifs & IA
│   │   │   │   ├── controller/
│   │   │   │   ├── service/    # ML models, scoring, confiances
│   │   │   │   ├── repository/
│   │   │   │   ├── model/      # Prediction, ModelRun, FeatureSet...
│   │   │   │   â── dto/
│   │   │   ├── user/           # Gestion des utilisateurs
│   │   │   │   ├── controller/
│   │   │   │   ├── service/
│   │   │   │   ├── repository/
│   │   │   │   ├── model/      # User, Preference, Portfolio...
│   │   │   │   â── dto/
│   │   │   â── betting/        # Suivi des paris & bankroll
│   │   │       ├── controller/
│   │   │       ├── service/    # Bankroll management, ROI, yield
│   │   │       ├── repository/
│   │   │       ├── model/      # Bet, BetResult, Bankroll, Strategy...
│   │   │       â── dto/
│   │   â── SportBettingApplication.java
│   ├── src/main/resources/
│   │   ├── application.yml
│   │   ├── application-dev.yml
│   │   ├── application-prod.yml
│   │   â── db/migration/       # Flyway migrations (V1__init.sql, ...)
│   ├── src/test/java/com/sportbetting/
│   │   ├── modules/            # Tests par module
│   │   â── SportBettingApplicationTests.java
│   ├── Dockerfile
│   â── pom.xml
│
â── frontend/                   # SPA — Next.js / TypeScript / TailwindCSS
│   ├── src/
│   │   ├── app/                # App Router (Next.js 13+)
│   │   │   ├── (auth)/         # Routes auth (login, register)
│   │   │   ├── (dashboard)/    # Routes protégées du dashboard
│   │   │   │   ├── matches/    # Page matchs & données sportives
│   │   │   │   ├── odds/       # Page cotes & comparateur
│   │   │   │   ├── analytics/  # Page analyses & statistiques
│   │   │   │   ├── predictions/# Page prédictions IA
│   │   │   │   ├── betting/    # Page suivi paris & bankroll
│   │   │   │   â── settings/   # Paramètres utilisateur
│   │   │   ├── api/            # API routes (proxies vers backend)
│   │   │   ├── globals.css
│   │   │   ├── layout.tsx
│   │   │   â── page.tsx
│   │   ├── components/         # Composants React partagés
│   │   │   ├── ui/             # Composants UI de base (Button, Card, Modal...)
│   │   │   ├── layout/         # Sidebar, Header, Footer, Breadcrumbs
│   │   │   ├── charts/         # Graphiques (Recharts / Chart.js)
│   │   │   ├── tables/         # Tables de données (matches, odds, bets)
│   │   │   â── forms/          # Forms réutilisables
│   │   ├── lib/                # Utilitaires frontend
│   │   │   ├── api/            # Client API (axios/fetch wrappers)
│   │   │   ├── auth/           # Helpers auth (JWT, tokens)
│   │   │   ├── constants/      # Constantes frontend
│   │   │   ├── hooks/          # Custom React hooks
│   │   │   â── utils/          # Fonctions utilitaires
│   │   ├── store/              # État global (Zustand / Redux Toolkit)
│   │   │   ├── authStore.ts
│   │   │   ├── matchesStore.ts
│   │   │   ├── oddsStore.ts
│   │   │   â── bettingStore.ts
│   │   ├── types/              # Interfaces TypeScript
│   │   │   ├── auth.d.ts
│   │   │   ├── match.d.ts
│   │   │   ├── odds.d.ts
│   │   │   ├── analytics.d.ts
│   │   │   â── betting.d.ts
│   │   â── styles/             # Styles Tailwind & CSS custom
│   ├── public/                 # Assets statiques
│   │   ├── images/
│   │   â── favicon.ico
│   ├── Dockerfile
│   ├── next.config.ts
│   ├── tailwind.config.ts
│   ├── tsconfig.json
│   ├── package.json
│   â── postcss.config.js
│
â── database/                   # Scripts & seed data
│   ├── seeds/                  # Données de test / seed
│   │   ├── V101__seed_sports.sql
│   │   ├── V102__seed_leagues.sql
│   │   â── V103__seed_teams.sql
│   ├── backups/                # Templates de backup
│   â── sql-scripts/            # Scripts SQL utilitaires
│
â── docker-compose.yml          # Orchestration services (app, db, frontend)
â── docker-compose.dev.yml      # Overrides pour le dev local
â── .env.example                # Variables d'environnement template
â── .gitignore
â── README.md
```

---

## ð Rôle de chaque dossier

### `backend/` — API RESTful
| Dossier | Responsabilité |
|---------|---------------|
| `config/` | Configuration Spring (Security, JPA, CORS, Swagger/OpenAPI, Actuator) |
| `core/` | Code transversal : enums, exceptions, utilitaires, DTOs communs |
| `modules/auth/` | Auth JWT/OAuth2, rôles, permissions, refresh tokens |
| `modules/sport-data/` | Import ETL des données sportives (matchs, équipes, ligues, joueurs) |
| `modules/odds/` | Agrégation des cotes bookmakers, détection value bets, alertes |
| `modules/analytics/` | Calculs statistiques : xG, forme, H2H, trends, indicateurs |
| `modules/prediction/` | Modèles ML : probabilités, scores de confiance, feature engineering |
| `modules/user/` | CRUD utilisateurs, préférences, profils |
| `modules/betting/` | Bankroll management, suivi paris, ROI, yield, staking |
| `resources/db/migration/` | Migrations Flyway (schema + data) |

### `frontend/` — Application Next.js
| Dossier | Responsabilité |
|---------|---------------|
| `app/` | Pages & routes (App Router) |
| `components/ui/` | Composants atomiques (Shadcn-like) |
| `components/charts/` | Visualisations données |
| `lib/api/` | Couche de communication avec le backend |
| `store/` | Gestion d'état global (Zustand) |
| `types/` | Contrats TypeScript partagés |

### `database/` — Couche données
| Dossier | Responsabilité |
|---------|---------------|
| `seeds/` | Données initiales de test |
| `backups/` | Scripts de sauvegarde |
| `sql-scripts/` | Requêtes utilitaires |

### Infrastructure
| Fichier | Responsabilité |
|---------|---------------|
| `docker-compose.yml` | Services : app, db, frontend |
| `docker-compose.dev.yml` | Hot-reload, volumes dev |
| `.env.example` | Template variables |

---

## ð Conventions de développement

### ð️ Naming Conventions

| Élément | Convention | Exemple |
|---------|-----------|---------|
| Packages | `com.sportbetting.modules.{module}` | `com.sportbetting.modules.analytics` |
| Classes Controller | `{Entity}Controller` | `MatchController` |
| Classes Service | `{Entity}Service` / `{Entity}ServiceImpl` | `AnalyticsService` |
| Classes Repository | `{Entity}Repository` | `MatchRepository` |
| Classes Entity | Nom singulier | `Match`, `Odds` |
| DTOs | `{Entity}Request` / `{Entity}Response` / `{Entity}DTO` | `MatchRequest` |
| Interfaces TS | PascalCase | `MatchData`, `OddsComparison` |
| Variables TS | camelCase | `matchId`, `oddsValue` |
| Composants React | PascalCase | `MatchCard`, `OddsTable` |
| Hooks | `use` prefix | `useMatches`, `useAuth` |
| Migrations Flyway | `V{version}__description.sql` | `V1__create_users.sql` |

### ð Branching Strategy (Git Flow)

```
main â───────────────────────────────────── production
  â── develop â──────────────────────────── intégration
        ├── feature/USER-123-match-import
        ├── feature/USER-124-odds-crawler
        ├── feature/USER-125-prediction-engine
        â── hotfix/SECURITY-001-jwt-expiry
```

- `main` → environnement production
- `develop` → environnement staging/intégration
- `feature/JIRA-{id}-description` → nouvelles fonctionnalités
- `bugfix/JIRA-{id}-description` → corrections
- `hotfix/JIRA-{id}-description` → correctifs urgents production

### ð Commit Convention (Conventional Commits)

```
type(scope): description

[optional body]

[optional footer]
```

| Type | Usage |
|------|-------|
| `feat` | Nouvelle fonctionnalité |
| `fix` | Correction de bug |
| `refactor` | Refactor sans changement fonctionnel |
| `chore` | Tâches d'entretien (deps, config) |
| `docs` | Documentation |
| `test` | Tests |
| `ci` | CI/CD |
| `perf` | Optimisation performance |

**Exemples :**
```
feat(sport-data): add match import from API endpoint
fix(odds): resolve timezone offset in odds comparison
refactor(analytics): extract trend calculation to dedicated service
chore(deps): upgrade Spring Boot to 4.0.1
```

### ð Testing Strategy

```
backend/src/test/java/
â── modules/
│   ├── sport-data/
│   │   ├── service/MatchImportServiceTest.java
│   │   â── repository/MatchRepositoryTest.java
│   ├── analytics/
│   │   â── service/AnalyticsEngineTest.java
│   â── prediction/
│       â── service/PredictionServiceTest.java
â── SportBettingApplicationTests.java
```

- **Unit tests** : chaque service, chaque repository
- **Integration tests** : controllers avec `@SpringBootTest` + H2
- **Coverage cible** : ≥ 80%

### ð API Conventions (REST)

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| `GET` | `/api/v1/matches` | Liste des matchs |
| `GET` | `/api/v1/matches/{id}` | Détail d'un match |
| `POST` | `/api/v1/matches/import` | Import batch de matchs |
| `GET` | `/api/v1/odds?matchId={id}` | Cotes d'un match |
| `GET` | `/api/v1/analytics/match/{id}` | Stats d'un match |
| `GET` | `/api/v1/predictions/match/{id}` | Prédiction IA |
| `POST` | `/api/v1/betting/bets` | Enregistrer un pari |
| `GET` | `/api/v1/betting/portfolio` | Portfolio utilisateur |

- Versionnage via path `/api/v1/`
- Pagination : `?page=0&size=20&sort=date,desc`
-erreurs : `{ "code": "MATCH_NOT_FOUND", "message": "...", "details": {...} }`

### ð UI Conventions

- **Framework CSS** : TailwindCSS + shadcn/ui
- **Design system** : Dark mode par défaut (thème paris sportif)
- **Couleurs principales** :
  - Primary : `#00D26A` (vert — gain)
  - Secondary : `#FF4444` (rouge — perte)
  - Accent : `#FFB800` (jaune — alerte)
  - Background : `#0F1117` (noir profond)
- **Graphiques** : Recharts ou Chart.js
- **Icônes** : Lucide React

---

## ð Prochaines étapes

1. ✅ Structure du projet définie
2. â Création des fichiers backend (pom.xml, Application, configs)
3. â Création des fichiers frontend (package.json, Next.js config)
4. â Schema PostgreSQL + migrations Flyway
5. â Dockerisation
6. â Implémentation module par module

---

> â️ **Disclaimer** : Cette plateforme est un outil d'aide à la décision. Les paris sportifs comportent des risques financiers. Utilisez de manière responsable.#   s p o r t - b e t t i n g - a i  
 