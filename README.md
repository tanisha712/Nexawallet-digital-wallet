# NexaWallet

A full-stack digital wallet where users can register, add money, send money to other users by email and track every transaction. It is built like a real payments system: every transfer is atomic, recorded in a double-entry ledger, protected against double-spending with database row locks, and made safe to retry with idempotency keys. Admins can manage users and wallets, block accounts and reconcile the ledger.

> Learning / portfolio project. Money is simulated; no real bank, card or UPI is connected.

## Features

- Register / login with JWT access tokens and rotating refresh tokens (httpOnly cookie)
- Wallet balance, send money by email, add / withdraw (simulated), paginated history
- Double-entry ledger (every transfer = 1 debit + 1 credit), enforced by PostgreSQL triggers
- Pessimistic locking (`SELECT … FOR UPDATE`) in a fixed order: no double-spend, no deadlocks
- Idempotency keys: a double click or retry never sends money twice
- Failed transfers recorded with a reason; no negative balances
- Admin dashboard: stats, users, wallets, block/unblock, transactions with ledger entries, reconciliation
- Swagger / OpenAPI docs

## Tech Stack

**Backend:** Java 21, Spring Boot 3, Spring Security, Spring Data JPA, PostgreSQL, Flyway, JWT, BCrypt
**Frontend:** React, TypeScript, Vite, Tailwind CSS, Axios, React Router
**Testing:** JUnit 5, Mockito, MockMvc, Testcontainers, Vitest, Testing Library
**DevOps:** Docker, Docker Compose, nginx

## Run with Docker

```bash
cp .env.example .env
# edit .env: set DB_PASSWORD and JWT_SECRET (generate with: openssl rand -base64 48)
docker compose up --build
```

- App: http://localhost:3000
- API: http://localhost:8080
- Swagger: http://localhost:3000/swagger-ui.html

## Run locally (macOS)

```bash
brew install openjdk@21 maven postgresql@16 node
brew services start postgresql@16
createdb nexawallet
```

**Backend**

```bash
cd backend
export DB_URL=jdbc:postgresql://localhost:5432/nexawallet
export DB_USERNAME=$(whoami)
export DB_PASSWORD=
export JWT_SECRET=$(openssl rand -base64 48)
export ADMIN_EMAIL=admin@nexawallet.local
export ADMIN_PASSWORD='choose-a-long-password'
mvn spring-boot:run
```

**Frontend** (new terminal)

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173

## Tests

```bash
# backend (uses an existing empty Postgres database; or just `mvn test` with Docker running)
createdb nexawallet_test
cd backend
TEST_DATABASE_URL=jdbc:postgresql://localhost:5432/nexawallet_test TEST_DATABASE_USERNAME=$(whoami) mvn test

# frontend
cd frontend
npm test
npm run build
```

## Project Structure

```
backend/    Spring Boot API (controllers, services, repositories, security, Flyway migrations)
frontend/   React + TypeScript app
scripts/    Database invariant checks (Python)
docker-compose.yml
```
