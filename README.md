# Panini World Cup 2026 Digital Collection 🏆⚽

[![Angular](https://img.shields.io/badge/Angular-21-DD0031?logo=angular&logoColor=white)](https://angular.dev/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Python](https://img.shields.io/badge/Python-FastAPI-3776AB?logo=python&logoColor=white)](https://python.org/)
[![Kafka](https://img.shields.io/badge/Kafka-Streaming-231F20?logo=apachekafka&logoColor=white)](https://kafka.apache.org/)

[![My Skills](https://skillicons.dev/icons?i=angular,ts,java,spring,python,fastapi,postgres,mongodb,elasticsearch,kafka,docker,keycloak,git,github)](https://skillicons.dev)

A multi-service digital sticker collection and trading platform inspired by the 2026 World Cup. The repository combines an Angular collection UI, multiple Spring Boot services, Python recommendation and analytics applications, Kafka event streaming and PostgreSQL infrastructure.

---

## ✨ Platform Features

- **Digital collection management:** view sticker collections and ownership data.
- **Collection analytics:** calculate nation, group and continent completion statistics.
- **Trade assistance:** compare two users' collections and suggest possible exchanges.
- **Trade request generation:** generate trade suggestions for a user.
- **Team generation:** process owned-player events and expose team-generation routes.
- **Tournament AI workflow:** Kafka consumer service for tournament-related requests.
- **Team management and tournament services:** independent Spring Boot applications.
- **Authentication integration:** Keycloak-compatible JWT resource-server dependencies in the backend modules.
- **Analytics refresh events:** Python consumers process refresh requests and publish updated statistics.

## 🧠 Python AI / Analytics Services

| Project | Responsibility | Main technologies |
|---|---|---|
| `panini-team-generator` | FastAPI team-generation API; creates Elasticsearch indices and starts a Kafka consumer for owned-player events. | FastAPI, Kafka Python client, Elasticsearch |
| `panini-tournament-ai` | FastAPI process that starts a Kafka consumer for tournament AI requests. | FastAPI, Kafka Python client |
| `panini-wc-analysis` | Consumes `stickers-refresh-topic`, calculates nation/group/continent statistics and publishes results. | pandas, NumPy, Matplotlib, PostgreSQL, SQLAlchemy, Kafka |
| `panini-wc-recommend` | FastAPI sticker recommendation and trade-request endpoints backed by PostgreSQL. | FastAPI, SQLAlchemy, PostgreSQL, NumPy, SciPy |

### Recommendation endpoints

The recommendation service currently exposes:

- `GET /recommendations?user1=...&user2=...` — compare two users and generate sticker recommendations.
- `GET /trade-request?email=...` — generate a trade-request proposal for a user.

### Analytics event flow

The analytics worker listens to `stickers-refresh-topic`. A refresh message identifies the user whose collection changed; the worker recalculates:

1. Nation-level completion.
2. Group-level completion.
3. Continent-level completion.

The current worker uses the host Kafka listener `localhost:29092`. Configure it to match the Compose network if you run it inside a container.

## 🏗️ Architecture

```mermaid
flowchart TD
  Collector[Collector / User] --> UI[Angular 21 UI]
  UI --> Backend[Panini Spring Boot backend]
  UI --> Team[Team Management service]
  UI --> Tournaments[Tournament service]

  Backend --> PG[(PostgreSQL)]
  Backend --> Mongo[(MongoDB dependency)]
  Backend <--> Kafka[(Kafka)]
  Team --> Mongo
  Team <--> Kafka
  Tournaments --> PG
  Tournaments <--> Kafka

  subgraph Python[Python services]
    TeamGen[Team Generator]
    TournamentAI[Tournament AI]
    Analysis[Collection Analytics]
    Recommend[Sticker Recommendations]
  end
  TeamGen <--> Kafka
  TournamentAI <--> Kafka
  Analysis <--> Kafka
  Recommend --> PG
```

This diagram summarizes the checked-in application boundaries and declared dependencies. Not every backend module is started by the infrastructure Compose file.

## 🧩 Java Services

| Module | Framework / Java | Declared responsibilities and integrations |
|---|---|---|
| `panini-wc-backend` | Spring Boot 4.0.6, Java 21 | Main application; JPA/PostgreSQL, MongoDB, Kafka/Kafka Streams, Elasticsearch and OAuth2 resource-server security dependencies |
| `panini-team-management` | Spring Boot 4.1.0, Java 21 | Team management; MongoDB, Kafka, Actuator, validation and Spring Security / OAuth2 resource-server dependencies |
| `paninitorunaments` | Spring Boot 4.1.0, Java 21 | Tournament application; PostgreSQL, MongoDB, Kafka/Kafka Streams and Actuator |

Each Maven application has its own `pom.xml` and Maven wrapper. Run and build each module from its own directory.

## 🎨 Angular Frontend

The frontend lives in `panini-wc-ui/` and uses:

- Angular 21.2 and TypeScript 5.9
- Bootstrap 5.3
- Chart.js
- Keycloak Angular and keycloak-js
- RxJS
- Vitest and jsdom test tooling
- Prettier

Run it with:

```bash
cd panini-wc-ui
npm ci
npm start
```

The development server normally runs at [http://localhost:4200](http://localhost:4200).

## 🗄️ Infrastructure

The Compose file is `panini-wc-env/docker-compose.yml`.

| Component | Host port | Purpose |
|---|---:|---|
| PostgreSQL 16 | 5445 | Relational collection data |
| pgAdmin | 5091 | PostgreSQL administration |
| Kafka | 29092 | Host listener |
| Zookeeper | internal 2181 | Kafka coordination |
| Kafka UI | 8086 | Topic / consumer inspection |

Start the infrastructure:

```bash
docker compose -f panini-wc-env/docker-compose.yml up -d
docker compose -f panini-wc-env/docker-compose.yml ps
```

**Important:** this Compose file currently defines PostgreSQL, pgAdmin, Zookeeper, Kafka and Kafka UI. Although some Java POMs declare MongoDB and Elasticsearch dependencies, MongoDB and Elasticsearch containers are not defined in this Compose file. Provide those services separately when running modules that require them.

## 🚀 Getting Started

### Prerequisites

- Java 21 and Maven
- Node.js and npm
- Python 3.11+ (check each project's requirements)
- Docker Desktop / Docker Engine with Compose
- PostgreSQL, Kafka, and any additional MongoDB / Elasticsearch services required by the selected module

### Start infrastructure

```bash
git clone https://github.com/kerfaiyass54/panini-wc-26-digital.git
cd panini-wc-26-digital
docker compose -f panini-wc-env/docker-compose.yml up -d
```

### Run a Java application

For example:

```bash
cd panini-wc-backend
./mvnw spring-boot:run
```

Run the other modules from `panini-team-management` and `paninitorunaments` in their respective directories.

Build/test:

```bash
./mvnw clean verify
```

### Run Python applications

Create one virtual environment per Python project:

```bash
cd panini-wc-analysis
python -m venv .venv
# activate the environment
pip install -r requirements.txt
python app.py
```

Other entry points:

- `panini-team-generator`: `uvicorn app.main:app --reload`
- `panini-tournament-ai`: `uvicorn app.main:app --reload`
- `panini-wc-recommend`: `uvicorn app.main:app --reload`

Configure PostgreSQL, Kafka, Elasticsearch and CORS values as required by each service.

### Run the Angular UI

```bash
cd panini-wc-ui
npm ci
npm start
```

## ⚙️ Configuration & Security

- Use local environment variables for database, Kafka, Elasticsearch and Keycloak settings.
- Replace development credentials before sharing or deploying any environment.
- Restrict CORS to the deployed frontend origin.
- Secure Kafka, PostgreSQL, MongoDB and Elasticsearch for non-local environments.
- Validate collection ownership on all trade and recommendation requests.
- Treat generated trades as suggestions; verify sticker ownership and trade eligibility in the authoritative backend before executing a trade.
- Keep API keys, passwords, user data and dataset files out of source control.

## 🧪 Testing & Quality

- Java modules: `./mvnw test` or `./mvnw clean verify`.
- Angular: `npm test` and `npm run build` in `panini-wc-ui`.
- Python: install requirements and validate each API/consumer against the expected Kafka topics.
- Test collection analytics with known sample collections and verify the resulting counts before publishing them.

## 📁 Repository Structure

```text
panini-wc-26-digital/
├── panini-wc-ui/                 # Angular collection UI
├── panini-wc-backend/            # Main Spring Boot API
├── panini-team-management/       # Team management service
├── paninitorunaments/            # Tournament service
├── panini-team-generator/        # Python team generation
├── panini-tournament-ai/         # Python tournament consumer
├── panini-wc-analysis/           # Kafka-driven collection analytics
├── panini-wc-recommend/         # Sticker / trade recommendations
└── panini-wc-env/                # Docker Compose infrastructure
```

## 🤝 Contributing

1. Create a feature branch scoped to the relevant service.
2. Keep the Java, Angular and Python applications independently maintainable.
3. Document Kafka topics and message payload changes.
4. Add tests for ownership, recommendation logic and analytics calculations.
5. Update this README when a service, port or infrastructure dependency changes.

---

**Collect, analyze and trade your way through the 2026 World Cup.**
