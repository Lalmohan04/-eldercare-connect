# System Design and Architecture

This document describes how ElderCare Connect is structured, how requests flow through the system, and which design decisions shape the current MVP. It documents the implementation as it exists today, including its deliberate simplifications.

## 1. Purpose and scope

ElderCare Connect coordinates a small home-care workflow:

- A **family** member requests a visit for a patient.
- A **coordinator (ADMIN)** reviews requests and assigns a **caregiver**.
- Authorized staff update the visit status and record patient vitals.
- Everyone sees a dashboard summary appropriate to their role.

The application is a portfolio prototype. It uses synthetic data and is not a clinical system.

## 2. System context

```mermaid
flowchart TB
    Family[Family member] -->|Requests visits| SPA
    Staff[Coordinator / Caregiver / Doctor] -->|Reviews and records| SPA
    SPA[ElderCare Connect SPA<br/>React + Vite] -->|REST over HTTPS/HTTP<br/>JSON + Bearer JWT| API[ElderCare Connect API<br/>Node.js + Express]
    API -->|SQL via pg Pool| DB[(PostgreSQL<br/>eldercare_connect)]
```

The browser is a pure client. It holds a JWT in `localStorage` and never connects to PostgreSQL directly.

## 3. Container and component view

```mermaid
flowchart LR
    subgraph Browser["Browser"]
        UI["React components<br/>(auth, dashboard, requests, vitals)"]
        Store["localStorage<br/>ec_token, ec_user"]
        Client["Axios API client<br/>VITE_API_URL"]
        UI <--> Store
        UI --> Client
    end

    subgraph APIProcess["Express process (port 5000)"]
        CORS["CORS middleware<br/>CLIENT_ORIGIN"]
        Body["express.json<br/>100 kb limit"]
        Routes["Route handlers<br/>/api/*"]
        MW["auth / allow middleware"]
        CORS --> Body --> Routes
        Routes --> MW
    end

    subgraph DataProcess["PostgreSQL"]
        Pool["pg.Pool"]
        Tables["users / care_requests / vital_records"]
        Pool --> Tables
    end

    Client -->|HTTP| CORS
    MW -->|Authorized handlers| Pool
```

### Backend components

| File | Responsibility |
| --- | --- |
| `backend/src/server.js` | Express app configuration, all REST route handlers, server startup |
| `backend/src/auth.js` | `auth` (JWT verification) and `allow(...roles)` (role guard) middleware |
| `backend/src/db.js` | Single shared `pg.Pool` and a thin `query(text, params)` wrapper |

There is no separate service, repository or controller layer. Route handlers perform validation and SQL inline. This keeps the MVP small and readable at the cost of testability and separation of concerns.

### Frontend components

| Area | Implementation |
| --- | --- |
| Entry point | `frontend/src/main.jsx` — one `App` component renders auth or workspace |
| Navigation | Local `tab` state (`Overview`, `Care requests`, `Health records`, `Care team`) |
| API access | Axios calls with `Authorization: Bearer <token>` from `localStorage` |
| Styling | Single `frontend/src/style.css` |
| Data refresh | `refresh()` fetches dashboard, requests and vitals together after login or mutation |

## 4. Request flow

### 4.1 Authentication

```mermaid
sequenceDiagram
    participant U as User
    participant F as React SPA
    participant A as Express API
    participant D as PostgreSQL

    U->>F: Submit email + password
    F->>A: POST /api/auth/login
    A->>D: SELECT * FROM users WHERE email = $1
    D-->>A: user row + password_hash
    A->>A: bcrypt.compare(password, hash)
    alt Password matches
        A->>A: jwt.sign({id,name,email,role}, JWT_SECRET, 8h)
        A-->>F: 200 { user, token }
        F->>F: Save token + user in localStorage
    else Invalid credentials
        A-->>F: 401 { error }
    end
```

Registration follows the same shape with `bcrypt.hash(password, 12)` and an `INSERT` that returns the new user. The role is not read from the request body; the database default `FAMILY` applies.

Every subsequent API call passes the token in the `Authorization` header. `auth()` verifies the signature and expiry, attaches `req.user`, and `allow(...roles)` checks membership before the handler runs.

### 4.2 Creating a care request

```mermaid
sequenceDiagram
    participant U as Family user
    participant F as React SPA
    participant A as Express API
    participant D as PostgreSQL

    U->>F: Submit request form
    F->>A: POST /api/requests + Bearer token
    A->>A: auth() verifies JWT
    A->>A: Validate required fields
    A->>D: INSERT INTO care_requests(..., family_id = req.user.id)
    D-->>A: created row
    A-->>F: 201 + row
    F->>A: GET /api/dashboard, /api/requests, /api/vitals
    A-->>F: refreshed data
```

The family link comes from the **token**, not from user input, so a caller cannot create a request on behalf of another account through this endpoint.

### 4.3 Assigning a caregiver

```mermaid
sequenceDiagram
    participant AD as ADMIN
    participant F as React SPA
    participant A as Express API
    participant D as PostgreSQL

    AD->>F: Select request + caregiver
    F->>A: PATCH /api/requests/:id/assign
    A->>A: auth() then allow('ADMIN')
    A->>D: SELECT id FROM users WHERE id=$1 AND role='CAREGIVER'
    alt Valid caregiver
        A->>D: UPDATE care_requests SET caregiver_id=$1, status='ASSIGNED'
        D-->>A: updated row
        A-->>F: 200 + row
    else Not a caregiver account
        A-->>F: 400 { error }
    end
```

### 4.4 Request lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING: Family creates request
    PENDING --> ASSIGNED: ADMIN assigns caregiver
    ASSIGNED --> IN_PROGRESS: ADMIN / CAREGIVER
    IN_PROGRESS --> COMPLETED: ADMIN / CAREGIVER
    PENDING --> CANCELLED: ADMIN / CAREGIVER
    ASSIGNED --> CANCELLED: ADMIN / CAREGIVER
    IN_PROGRESS --> CANCELLED: ADMIN / CAREGIVER
```

> **Implementation note:** the `PATCH /api/requests/:id/status` endpoint validates only the *target* value (`IN_PROGRESS`, `COMPLETED`, `CANCELLED`). It does not enforce the transition arrows above. The diagram therefore describes the intended lifecycle, not a server-side state machine.

## 5. Authorization model

### 5.1 Roles

| Role | Meaning | Typical actions |
| --- | --- | --- |
| `FAMILY` | Family member requesting care | Create and view own requests |
| `CAREGIVER` | Care professional | View all requests, update status, record vitals |
| `DOCTOR` | Clinician | View all requests, record vitals |
| `ADMIN` | Care coordinator | Everything above plus caregiver assignment |

Roles are stored as a `VARCHAR(20)` with a `CHECK` constraint in PostgreSQL. Self-registration cannot choose a role; promotion is a manual SQL update.

### 5.2 Endpoint authorization matrix

| Endpoint | Public | Authenticated | `FAMILY` | `CAREGIVER` | `DOCTOR` | `ADMIN` |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| `GET /api/health` | ✅ | — | ✅ | ✅ | ✅ | ✅ |
| `POST /api/auth/register` | ✅ | — | ✅ | ✅ | ✅ | ✅ |
| `POST /api/auth/login` | ✅ | — | ✅ | ✅ | ✅ | ✅ |
| `GET /api/me` | — | ✅ | ✅ | ✅ | ✅ | ✅ |
| `GET /api/requests` | — | ✅ | Own only | All | All | All |
| `POST /api/requests` | — | ✅ | ✅ | ✅ | ✅ | ✅ |
| `PATCH /api/requests/:id/assign` | — | — | — | — | — | ✅ |
| `PATCH /api/requests/:id/status` | — | — | — | ✅ | — | ✅ |
| `GET /api/vitals` | — | ✅ | ✅ | ✅ | ✅ | ✅ |
| `POST /api/vitals` | — | — | — | ✅ | ✅ | ✅ |
| `GET /api/dashboard` | — | ✅ | Scoped to own requests | Global | Global | Global |

### 5.3 Data scoping

Scoping is implemented with SQL, not ORM policies:

- **Requests:** staff roles (`ADMIN`, `DOCTOR`, `CAREGIVER`) receive all rows; `FAMILY` receives rows where `family_id = req.user.id`.
- **Dashboard:** the same scope applies to `total`, `pending` and `completed`. The `vitalRecords` counter is currently global for all roles.
- **Vitals:** every authenticated user can read the latest 100 entries. This is a known MVP simplification.

## 6. Data design

The relational model has three entities with two relationships from `users` to `care_requests` (owner and assignee) and one from `users` to `vital_records` (author). See [DATABASE.md](DATABASE.md) for the full ER diagram, columns, constraints, cascades and indexes.

Design choices:

- `SERIAL` primary keys keep the demo simple.
- Enumerated values are enforced by `CHECK` constraints rather than PostgreSQL enum types, making values easy to inspect and extend.
- `ON DELETE CASCADE` on `family_id` removes a family's requests with their owner.
- `ON DELETE SET NULL` on `caregiver_id` keeps a request when a caregiver account is deleted, leaving it unassigned.
- Indexes cover the two common filters: requests by family and by status, plus vitals by patient name.

## 7. Cross-cutting concerns

| Concern | Current approach |
| --- | --- |
| Configuration | `dotenv` loads `backend/.env`; Vite injects `VITE_*` variables at build/dev time |
| CORS | Single allowed origin from `CLIENT_ORIGIN` |
| Transport | JSON bodies limited to 100 kb |
| Password storage | `bcryptjs`, cost factor 12 |
| Sessions | Stateless JWT, 8-hour expiry, stored in browser `localStorage` |
| Errors | Route-local `try/catch` returning `{ error }`; no global error handler |
| Validation | Manual checks in handlers; required fields and role-specific allow-lists |
| Logging | Console output from Express/Nodemon/Vite only |

## 8. Development and runtime view

Both processes run independently in development:

```text
npm run dev   (backend)   → http://localhost:5000
npm run dev   (frontend)  → http://localhost:5173
```

Nodemon restarts the API when backend files change; Vite hot-reloads the SPA. The database is a separately managed PostgreSQL instance identified by `DATABASE_URL`. See [DEVELOPMENT.md](DEVELOPMENT.md) for setup details.

## 9. Design decisions and trade-offs

| Decision | Benefit | Trade-off |
| --- | --- | --- |
| Single Express file | Easy to read and modify for a demo | Routes and business rules are coupled |
| JWT in `localStorage` | Simple stateless auth | Vulnerable to XSS; no revocation before expiry |
| SQL with `pg` directly | Transparent data access, no ORM overhead | No query builder, no automatic migrations |
| Check constraints for enums | Self-documenting schema | Changing values requires a constraint migration |
| Tab-based SPA | No router dependency | Deep links and browser history are not supported |
| Role promotion via SQL | No privileged admin UI needed | Not suitable for real users |

## 10. Limitations and future work

- No audit trail, rate limiting, input sanitization layer or global error handling
- Vitals are globally readable; dashboard vital counts are not scoped
- No tests, CI, migrations tool, backups or monitoring
- No admin UI for role management or caregiver onboarding
- No consent, encryption-at-rest policy, or healthcare/privacy compliance review

A production evolution would introduce a service layer, audited authorization, row-level security or policy-based data scoping, secure token storage, migrations, automated tests, observability and a formal compliance review.

---

Related documents: [README](../README.md) · [Database design](DATABASE.md) · [API reference](API.md) · [Development guide](DEVELOPMENT.md)
