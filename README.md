# StockSync Server

Distributed peer-to-peer inventory synchronization backend built with Java 17 and Spring Boot 3.x.

## Features

- Strict layered architecture (Controller, Service, Repository)
- PostgreSQL persistence with Flyway migrations
- WebSocket (STOMP) real-time inventory broadcasts
- Last-write-wins conflict resolution with version tie-breakers
- OpenAPI/Swagger UI

## Prerequisites

- Java 17
- Maven 3.9+
- PostgreSQL 14+ (or Docker)

## Quick Start

Option A (Docker, app + DB):

```bash
docker compose up --build
```

Option B (DB only + local app):

```bash
docker compose up -d postgres
./mvnw spring-boot:run
```

Open Swagger UI:

```
http://localhost:8080/swagger-ui
```

## Configuration

Environment variables are optional and have defaults:

- STOCKSYNC_DB_URL (default: jdbc:postgresql://localhost:5432/stocksync)
- STOCKSYNC_DB_USER (default: JDBC)
- STOCKSYNC_DB_PASSWORD (default: JDBC)
- STOCKSYNC_FLYWAY_ENABLED (default: true)

For local development with Docker, use the values in .env.example.

If you're running PostgreSQL 18 locally and see Flyway "Unsupported Database" errors,
either run the Docker database (PostgreSQL 16) or set STOCKSYNC_FLYWAY_ENABLED=false.

## REST API

- GET /api/inventory/items
- GET /api/inventory/items/{sku}
- POST /api/inventory/items
- PUT /api/inventory/items/{sku}
- GET /api/peers

Example create request:

```json
{
  "sku": "SKU-100",
  "name": "Widget",
  "quantity": 25
}
```

## WebSocket

- Endpoint: /ws
- Send: /app/inventory.sync
- Subscribe: /topic/inventory

Example STOMP payload:

```json
{
  "sku": "SKU-100",
  "name": "Widget",
  "quantity": 30,
  "updatedAt": "2026-04-29T12:00:00Z",
  "version": 2,
  "sourceNodeIp": "10.0.0.5"
}
```

## Database Migrations

Flyway migrations live in:

- src/main/resources/db/migration

## Tests

Run unit tests:

```bash
./mvnw test
```

## Frontend (React)

The frontend lives in the frontend folder and proxies API calls to the backend.

```bash
cd frontend
npm install
npm run dev
```

Optional environment overrides:

- VITE_API_BASE (example: http://localhost:8080)
- VITE_WS_URL (example: ws://localhost:8080/ws)
