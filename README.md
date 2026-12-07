# ElderCare Connect

[![Stack](https://img.shields.io/badge/stack-React%20%7C%20Express%20%7C%20PostgreSQL-2f7653)](#technology-stack)
[![Status](https://img.shields.io/badge/status-portfolio%20MVP-orange)](#security-and-limitations)
[![Data](https://img.shields.io/badge/data-synthetic%20only-blue)](#security-and-limitations)

A full-stack demo for coordinating home-care requests, caregiver assignments, appointments and patient vital records.

ElderCare Connect is a portfolio prototype inspired by common home-healthcare workflows. It demonstrates a small but realistic slice of a care-coordination product: families request visits, staff review and assign caregivers, and authorized users record vitals. **It is not affiliated with YORO Health, is not a clinical product, and must only be used with synthetic data.**

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [Technology stack](#technology-stack)
- [Architecture](#architecture)
- [Repository layout](#repository-layout)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Roles and permissions](#roles-and-permissions)
- [API overview](#api-overview)
- [Database](#database)
- [Demo account](#demo-account)
- [Documentation](#documentation)
- [Security and limitations](#security-and-limitations)

## Overview

The system is a classic three-tier web application:

1. A **React single-page application** provides the user interface for authentication, dashboards, care requests and health records.
2. An **Express REST API** owns business rules, authentication and authorization.
3. A **PostgreSQL database** stores users, care requests and vital records with referential integrity.

The API is the only component that talks to the database. The frontend never connects to PostgreSQL directly; it calls the API over HTTP with a bearer token.

## Features

- Register and sign in with bcrypt password hashing and signed JWT sessions
- Role-aware API with four roles: `FAMILY`, `CAREGIVER`, `DOCTOR`, `ADMIN`
- Create and list care requests, scoped to the owner for family users
- Assign a caregiver to a request (administrator-only endpoint)
- Update request status through a controlled state machine
- Record and view patient vital entries (authorized staff only for writes)
- Dashboard counters for requests and vitals

## Technology stack

| Layer | Technology | Role |
| --- | --- | --- |
| Presentation | React 18, Vite 5, Axios, Lucide React | SPA, routing-less tab navigation, API client |
| Application | Node.js, Express 4 | REST endpoints, middleware, validation |
| Data | PostgreSQL, `pg` | Relational storage, constraints, indexes |
| Authentication | `bcryptjs`, `jsonwebtoken` | Password hashing (cost 12), 8-hour JWTs |
| Developer tooling | Nodemon | Backend auto-reload during development |

## Architecture

```mermaid
flowchart LR
    Browser[Browser] -->|HTTP + JSON| UI[React SPA<br/>localhost:5173]
    UI -->|Axios + Bearer JWT| API[Express API<br/>localhost:5000]
    API -->|pg Pool / SQL| DB[(PostgreSQL<br/>eldercare_connect)]
```

Key design points:

- **Stateless API:** authentication is a signed JWT; the server keeps no session state.
- **Token payload:** `{ id, name, email, role }`, signed with `JWT_SECRET`, valid for 8 hours.
- **Scoped reads:** family accounts see only their own care requests; staff roles see all requests.
- **Single origin:** CORS is restricted to `CLIENT_ORIGIN` (default `http://localhost:5173`).

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for system context, component and sequence diagrams, authorization matrix and design decisions.

## Repository layout

```text
eldercare-connect/
├── backend/
│   ├── src/
│   │   ├── server.js       # Express app, routes, startup
│   │   ├── auth.js         # JWT verification and role middleware
│   │   └── db.js           # Shared pg connection pool
│   ├── schema.sql          # Idempotent database schema
│   ├── .env.example        # Environment template
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── main.jsx        # React application
│   │   └── style.css
│   ├── index.html
│   └── package.json
├── docs/
│   ├── ARCHITECTURE.md     # System design
│   ├── DATABASE.md         # Schema, tables and relationships
│   ├── API.md              # Endpoint reference
│   └── DEVELOPMENT.md      # Local development guide
└── README.md
```

## Getting started

### Prerequisites

- Node.js 18+ and npm
- PostgreSQL (running locally) and `psql` or pgAdmin

### 1. Create the database

```bash
createdb eldercare_connect
psql -d eldercare_connect -f backend/schema.sql
```

The schema uses `CREATE TABLE IF NOT EXISTS`, so it is safe to re-run.

### 2. Start the API

```bash
cd backend
cp .env.example .env        # Windows: copy .env.example .env
npm install
npm run dev
```

The API listens on `http://localhost:5000` by default. Verify with:

```bash
curl http://localhost:5000/api/health
# {"status":"ok","service":"ElderCare Connect API"}
```

### 3. Start the frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the URL Vite prints (normally <http://localhost:5173>).

> On Windows, use `copy .env.example .env` instead of `cp`.

## Configuration

### Backend (`backend/.env`)

| Variable | Example | Required | Description |
| --- | --- | --- | --- |
| `PORT` | `5000` | No | HTTP port for the API |
| `DATABASE_URL` | `postgresql://postgres:password@localhost:5432/eldercare_connect` | Yes | PostgreSQL connection string |
| `JWT_SECRET` | long random string | Yes | Signing secret for JWTs — keep private |
| `CLIENT_ORIGIN` | `http://localhost:5173` | No | Allowed CORS origin |

### Frontend (`frontend/.env`, optional)

| Variable | Example | Description |
| --- | --- | --- |
| `VITE_API_URL` | `http://localhost:5000` | API base URL; defaults to the example value |

`.env` files are ignored by Git. Only `.env.example` is tracked.

## Roles and permissions

| Role | Intended user | Capabilities |
| --- | --- | --- |
| `FAMILY` | Family member | Register/login, create care requests, view **only their own** requests, view dashboard and vitals |
| `CAREGIVER` | Caregiver | View all requests, update request status, write vitals |
| `DOCTOR` | Clinician | View all requests, write vitals |
| `ADMIN` | Coordinator | View all requests, assign caregivers, update status, write vitals |

Public self-registration always creates a `FAMILY` account — the role is never accepted from the request body. Elevating a user to staff is a manual database operation intended for a trusted administrator. See [docs/API.md](docs/API.md#authorization-matrix) for the endpoint-level matrix.

## API overview

Base URL: `http://localhost:5000`. Authenticated requests require `Authorization: Bearer <token>`.

| Method | Endpoint | Access | Purpose |
| --- | --- | --- | --- |
| `GET` | `/api/health` | Public | Service health check |
| `POST` | `/api/auth/register` | Public | Create a `FAMILY` account |
| `POST` | `/api/auth/login` | Public | Obtain JWT |
| `GET` | `/api/me` | Authenticated | Current user profile |
| `GET` | `/api/requests` | Authenticated | List requests (scoped by role) |
| `POST` | `/api/requests` | Authenticated | Create a care request |
| `PATCH` | `/api/requests/:id/assign` | `ADMIN` | Assign a caregiver |
| `PATCH` | `/api/requests/:id/status` | `ADMIN`, `CAREGIVER` | Update request status |
| `GET` | `/api/vitals` | Authenticated | List recent vitals |
| `POST` | `/api/vitals` | Staff roles | Record a vital entry |
| `GET` | `/api/dashboard` | Authenticated | Summary counters |

Full request/response examples and error codes: [docs/API.md](docs/API.md).

## Database

Three tables model the domain:

| Table | Purpose |
| --- | --- |
| `users` | Accounts, hashed passwords and roles |
| `care_requests` | Visit requests, status and family/caregiver links |
| `vital_records` | Patient measurements with the recording user |

```mermaid
erDiagram
    USERS ||--o{ CARE_REQUESTS : "family_id (owner)"
    USERS ||--o{ CARE_REQUESTS : "caregiver_id (assignee)"
    USERS ||--o{ VITAL_RECORDS : "recorded_by"
```

Schema, column types, constraints, cascades and indexes are documented in [docs/DATABASE.md](docs/DATABASE.md).

## Demo account

Register a new account through the UI. New registrations always receive the `FAMILY` role. To prepare a local demo caregiver or administrator, register first and then change the role in PostgreSQL:

```sql
UPDATE users SET role = 'CAREGIVER' WHERE email = 'caregiver@example.com';
-- or
UPDATE users SET role = 'ADMIN' WHERE email = 'admin@example.com';
```

Public registration deliberately does not accept a role field. Production role management must be restricted to authorized administrators.

## Documentation

- [System design and architecture](docs/ARCHITECTURE.md)
- [Database design, tables and relationships](docs/DATABASE.md)
- [REST API reference](docs/API.md)
- [Local development guide](docs/DEVELOPMENT.md)

## Security and limitations

This is a portfolio MVP, **not production-ready healthcare software**. It uses synthetic data only. Known limitations:

- No audit logging, rate limiting, email verification or password reset
- Minimal input validation; no centralized error-handling layer
- Vitals are visible to every authenticated user, and the dashboard vital count is global
- Secrets are supplied through local `.env` files with no secret-manager integration
- Role changes are manual SQL operations, not an admin UI
- No automated tests, backups, encryption policies, consent flows or compliance review

Before any real deployment, add robust authorization, audit logging, secure secret management, rate limiting, validation, tests, backups and applicable healthcare/privacy compliance review. **Do not enter real patient data.**

---

*Portfolio demonstration · synthetic records only · not a clinical service.*
