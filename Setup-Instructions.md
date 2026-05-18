# How to setup and run project


### Prerequisites

- Java 21
- Node.js 22 or higher
- Maven (or use the included `mvnw` wrapper)
- PostgreSQL (or use H2 for local development)

### Clone the Repository

```bash
git clone https://github.com/seanieStack/SoftwareArchitectureProject
cd e-library
```

## Environment Variables

Copy `.env.example` to `.env` and fill in your values before running via Docker Compose:

```bash
cp .env.example .env
```

| Variable | Description |
|---|---|
| `DOCKER_ORG` | Your Docker Hub username (for production builds) |
| `CORE_DB_USER` | PostgreSQL user for core-db |
| `CORE_DB_PASSWORD` | PostgreSQL password for core-db |
| `CORE_DB_NAME` | Database name for core-db |
| `SUPPORT_DB_USER` | PostgreSQL user for support-db |
| `SUPPORT_DB_PASSWORD` | PostgreSQL password for support-db |
| `SUPPORT_DB_NAME` | Database name for support-db |
| `RABBITMQ_USER` | RabbitMQ username |
| `RABBITMQ_PASSWORD` | RabbitMQ password |
| `JWT_SECRET` | Long random secret used to sign JWTs (min 32 chars) |
| `INTERNAL_SECRET` | Shared secret for service-to-service internal calls |
| `FRONTEND_BASE_URL` | Public frontend URL (e.g. `http://localhost:5173`) |
| `VITE_BACKEND_URL` | Backend URL used by the Vite dev server proxy |

All services are wired together automatically when using Docker Compose. For local development without Compose, each service reads these values from the environment or falls back to safe defaults defined in its `application.yml`.

## Running the Project

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Backend — core-service

```bash
cd backend/core-service
./mvnw spring-boot:run
```

### Backend — support-service

```bash
cd backend/support-service
./mvnw spring-boot:run
```

### API Gateway

```bash
cd backend/api-gateway
./mvnw spring-boot:run
```

The gateway starts on port **8080** and is the single entry point for all API requests. It requires `eureka-server` and `config-service` to be running first.

> **Recommended:** Use Docker Compose to start all services together:
> ```bash
> docker compose up --build
> ```

