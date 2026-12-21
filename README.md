# 📚 Lendly: Library Management System

[![Backend CI](https://github.com/mmj05/library-app-backend/actions/workflows/ci.yml/badge.svg)](https://github.com/mmj05/library-app-backend/actions/workflows/ci.yml) [![Frontend CI](https://github.com/mmj05/library-app-frontend/actions/workflows/ci.yml/badge.svg)](https://github.com/mmj05/library-app-frontend/actions/workflows/ci.yml)

A full-stack library app where members browse, borrow and review books, and admins manage the catalog and answer member questions. React + TypeScript frontend, Spring Boot + PostgreSQL backend, deployed on AWS.

🌐 **Live demo**: [d1xkx3ojykrl9.cloudfront.net](https://d1xkx3ojykrl9.cloudfront.net)

🔑 **Demo login** (regular member account): `demo@lendly.dev` / `ZPLIUIEioM2QbHx7Q`

> **Note on payments:** the late-fee flow is a **simulation**. Paying a fee clears the balance but no card is charged and no payment provider is called.

---

## ✨ Features

**Members**
- Browse and search a 32-book catalog by title or category (Frontend, Backend, Data, DevOps)
- Generated cover art for every title (SVG drawn from the book's title, author and category)
- Check out up to 5 books at a time, renew, return, and see full borrowing history
- Leave star ratings and reviews
- Ask the library questions and get a **red unread badge** in the navbar when an admin replies

**Admins**
- Add books, adjust copy counts, delete books that aren't on loan
- Answer member questions from a message center, with a badge for new, unseen questions

**Security and correctness**
- JWT authentication, BCrypt password hashing, role-based access (`USER` / `ADMIN`)
- Owner-scoped endpoints: users can only read their own messages, history and fees
- No public admin registration; admin and demo accounts are seeded from environment variables
- Optimistic locking on books so two people can't borrow the last copy at once

---

## 🏗 Architecture

```
Browser ──► CloudFront ──┬─► S3 (private, OAC)        static React build
                         └─► /api/* ► EC2 (Docker)    Spring Boot API
                                         │
                                         └─► RDS PostgreSQL 16 (private)
```

| Layer | Technology |
|---|---|
| Frontend | React 18, TypeScript, Bootstrap 5, React Router, Axios |
| Backend | Java 17, Spring Boot 3.3, Spring Security, Spring Data JPA |
| Database | PostgreSQL 16, schema versioned with Flyway (`ddl-auto=validate`) |
| Testing | JUnit 5, Mockito, MockMvc, Testcontainers (real Postgres) |
| Hosting | AWS: CloudFront, S3, EC2, RDS, SSM Parameter Store for secrets |

---

## 🧪 Testing

`./mvnw verify` runs 27 tests:
- Unit tests for the loan rules (checkout, renew, return)
- Security regression tests (no public admin signup, no leaked password hashes, forged JWTs rejected)
- A concurrency test: 10 threads race for one copy, exactly one wins
- Integration tests for the unread-message flow
- Flyway migrations applied to a real PostgreSQL container

Requires Docker running (Testcontainers).

---

## 🚀 Run it locally

**Prerequisites:** Docker, JDK 17+ (tested on 21), Node 18+.

**1. Database**
```bash
docker run -d --name lendly-pg -p 5432:5432 \
  -e POSTGRES_DB=library_db -e POSTGRES_USER=library -e POSTGRES_PASSWORD=localpass \
  postgres:16-alpine
```

**2. Backend**
```bash
cd backend
export DB_URL=jdbc:postgresql://localhost:5432/library_db
export DB_USERNAME=library
export DB_PASSWORD=localpass
export JWT_SECRET=local-dev-secret-at-least-32-bytes-long-123456
export SEED_ADMIN_EMAIL=admin@test.com
export SEED_ADMIN_PASSWORD=AdminPass123!
export SEED_DEMO_USER_EMAIL=user@test.com
export SEED_DEMO_USER_PASSWORD=UserPass123!
./mvnw spring-boot:run
```
Flyway creates the schema and loads the sample books on startup. Seed accounts are only created when the `SEED_*` variables are set.

**3. Frontend**
```bash
cd frontend
npm install
REACT_APP_API=http://localhost:8080/api npm start
```
Open http://localhost:3000 and sign in with the seeded accounts above.

---

## 🔗 API overview

| Area | Endpoints |
|---|---|
| Auth | `POST /api/auth/login`, `POST /api/auth/register`, `GET /api/auth/me` |
| Books (public) | `GET /api/books`, search by title or category |
| Books (member) | `/api/books/secure/*`: checkout, renew, return, current loans |
| Reviews | `GET /api/reviews/search/findByBookId`, `POST /api/reviews/secure` |
| Messages | `/api/messages/secure/mine`, `/add/message`, `/unread-count`, `/mark-read` |
| History and fees | `/api/histories/secure/mine`, `/api/payment/secure/fees` |
| Admin | `/api/admin/secure/*`: add/delete book, change quantity, open messages, unread count |
| Health | `GET /actuator/health` |

Everything under `/secure/` requires a valid JWT. Everything under `/api/admin/` additionally requires the `ADMIN` role.

---

## 🗂 Repositories

- Frontend: [library-app-frontend](https://github.com/mmj05/library-app-frontend)
- Backend: [library-app-backend](https://github.com/mmj05/library-app-backend)
- This repo wraps both as git submodules (`frontend/`, `backend/`).
