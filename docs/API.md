# REST API Reference

Base URL in local development: `http://localhost:5000`

All request and response bodies are JSON. Authenticated endpoints require:

```http
Authorization: Bearer <token>
```

The token is returned by `POST /api/auth/login` or `POST /api/auth/register` and is valid for **8 hours**.

## Conventions

### Error format

Errors are returned as a JSON object with a single `error` message:

```json
{ "error": "Incorrect email or password" }
```

### Status codes

| Code | Meaning |
| --- | --- |
| `200` | Successful read or update |
| `201` | Resource created |
| `400` | Missing/invalid input or invalid target value |
| `401` | Missing, invalid or expired token; bad credentials |
| `403` | Authenticated but role not allowed |
| `404` | Requested record not found |
| `409` | Duplicate email on registration |
| `500` | Unexpected server/database failure |

### Authorization matrix

| Endpoint | Public | `FAMILY` | `CAREGIVER` | `DOCTOR` | `ADMIN` |
| --- | :---: | :---: | :---: | :---: | :---: |
| `GET /api/health` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `POST /api/auth/register` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `POST /api/auth/login` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `GET /api/me` | — | ✅ | ✅ | ✅ | ✅ |
| `GET /api/requests` | — | Own rows | All rows | All rows | All rows |
| `POST /api/requests` | — | ✅ | ✅ | ✅ | ✅ |
| `PATCH /api/requests/:id/assign` | — | — | — | — | ✅ |
| `PATCH /api/requests/:id/status` | — | — | ✅ | — | ✅ |
| `GET /api/vitals` | — | ✅ | ✅ | ✅ | ✅ |
| `POST /api/vitals` | — | — | ✅ | ✅ | ✅ |
| `GET /api/dashboard` | — | Scoped | Global | Global | Global |

---

## Health

### `GET /api/health`

Public liveness check.

```bash
curl http://localhost:5000/api/health
```

```json
{ "status": "ok", "service": "ElderCare Connect API" }
```

---

## Authentication

### `POST /api/auth/register`

Creates a new account. **The role is always `FAMILY`**; a `role` field in the body is ignored.

**Body**

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `name` | string | Yes | Non-empty |
| `email` | string | Yes | Valid email; stored lowercase; unique |
| `password` | string | Yes | At least 8 characters |

```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H 'Content-Type: application/json' \
  -d '{"name":"Asha Rao","email":"asha@example.com","password":"LongPass123"}'
```

**201 response**

```json
{
  "user": { "id": 1, "name": "Asha Rao", "email": "asha@example.com", "role": "FAMILY" },
  "token": "<jwt>"
}
```

**Errors:** `400` missing fields or short password · `409` email already registered · `500` registration failed.

### `POST /api/auth/login`

```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"asha@example.com","password":"LongPass123"}'
```

**200 response** — same shape as registration: `{ "user": {...}, "token": "<jwt>" }`.

**Errors:** `400` (not explicitly handled; missing credentials fail authentication) · `401` incorrect email or password · `500` login failed.

### `GET /api/me`

Returns the authenticated user's profile.

```json
{ "id": 1, "name": "Asha Rao", "email": "asha@example.com", "role": "FAMILY" }
```

---

## Care requests

### `GET /api/requests`

Returns care requests newest first, with family and caregiver names.

- `FAMILY`: only rows where `family_id` equals the token's user id.
- `ADMIN`, `DOCTOR`, `CAREGIVER`: all rows.

```bash
curl http://localhost:5000/api/requests -H 'Authorization: Bearer <token>'
```

**200 response** (example row)

```json
{
  "id": 1,
  "patient_name": "Ramesh Rao",
  "service_type": "Nursing visit",
  "preferred_date": "2026-12-12T00:00:00.000Z",
  "address": "12 Oak Street",
  "notes": "Evening visit preferred",
  "status": "PENDING",
  "family_id": 1,
  "caregiver_id": null,
  "created_at": "2026-12-07T10:00:00.000Z",
  "family_name": "Asha Rao",
  "caregiver_name": null
}
```

### `POST /api/requests`

Creates a request for the authenticated family. `family_id` comes from the token and cannot be supplied by the caller.

**Body**

| Field | Type | Required |
| --- | --- | --- |
| `patient_name` | string | Yes |
| `service_type` | string | Yes |
| `preferred_date` | `YYYY-MM-DD` | Yes |
| `address` | string | Yes |
| `notes` | string | No (default `''`) |

```bash
curl -X POST http://localhost:5000/api/requests \
  -H 'Authorization: Bearer <token>' \
  -H 'Content-Type: application/json' \
  -d '{"patient_name":"Ramesh Rao","service_type":"Nursing visit","preferred_date":"2026-12-12","address":"12 Oak Street","notes":"Evening visit"}'
```

**201 response** — the created `care_requests` row.

**Errors:** `400` missing required fields · `401` no token · `500` insert failed.

### `PATCH /api/requests/:id/assign`

**`ADMIN` only.** Assigns a caregiver and sets status to `ASSIGNED`.

**Body:** `{ "caregiver_id": 2 }` — must reference an existing user whose role is `CAREGIVER`.

```bash
curl -X PATCH http://localhost:5000/api/requests/1/assign \
  -H 'Authorization: Bearer <admin-token>' \
  -H 'Content-Type: application/json' \
  -d '{"caregiver_id":2}'
```

**200 response** — updated row with `caregiver_id` and `status: "ASSIGNED"`.

**Errors:** `400` invalid/non-caregiver id · `401` no token · `403` role not `ADMIN` · `404` request not found · `500` assignment failed.

### `PATCH /api/requests/:id/status`

**`ADMIN` or `CAREGIVER`.** Updates the status.

**Body:** `{ "status": "IN_PROGRESS" | "COMPLETED" | "CANCELLED" }`

`PENDING` and `ASSIGNED` are not accepted as targets here — assignment sets `ASSIGNED`. The endpoint does not validate the current status, so transitions are not enforced server-side.

**200 response** — updated row.

**Errors:** `400` invalid status · `401` no token · `403` insufficient role · `404` request not found.

---

## Vitals

### `GET /api/vitals`

Returns the latest 100 vital entries for **all authenticated users**, newest first, with the recorder's name.

```json
{
  "id": 1,
  "patient_name": "Ramesh Rao",
  "systolic": 120,
  "diastolic": 80,
  "heart_rate": 72,
  "spo2": 98,
  "notes": "Routine check",
  "recorded_by": 3,
  "created_at": "2026-12-07T09:30:00.000Z",
  "recorded_by_name": "Deepa (Caregiver)"
}
```

### `POST /api/vitals`

**`ADMIN`, `DOCTOR` or `CAREGIVER` only.**

**Body**

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `patient_name` | string | Yes | Free text |
| `systolic` | integer | No | Empty → `NULL` |
| `diastolic` | integer | No | Empty → `NULL` |
| `heart_rate` | integer | No | Empty → `NULL` |
| `spo2` | integer | No | Empty → `NULL` |
| `notes` | string | No | Default `''` |

```bash
curl -X POST http://localhost:5000/api/vitals \
  -H 'Authorization: Bearer <staff-token>' \
  -H 'Content-Type: application/json' \
  -d '{"patient_name":"Ramesh Rao","systolic":120,"diastolic":80,"heart_rate":72,"spo2":98,"notes":"Routine check"}'
```

**201 response** — the created `vital_records` row. `recorded_by` is taken from the token.

**Errors:** `400` missing patient name · `401` no token · `403` insufficient role.

---

## Dashboard

### `GET /api/dashboard`

Returns summary counters.

- `FAMILY`: `total`, `pending` and `completed` are scoped to that family's requests.
- Staff roles: the same counters cover all requests.
- `vitalRecords` is currently global for every role.

```json
{ "total": 5, "pending": 2, "completed": 1, "vitalRecords": 12 }
```

---

## Notes for consumers

- The frontend stores `ec_token` and `ec_user` in `localStorage` and sends the bearer header on every API call.
- CORS allows only `CLIENT_ORIGIN` (default `http://localhost:5173`).
- Request bodies are limited to 100 kb.
- Error handling is implemented per route; there is no global error middleware, so a few handlers rely on Express's default 500 response.
- Only synthetic data should ever be sent to these endpoints.

---

Related documents: [README](../README.md) · [System design](ARCHITECTURE.md) · [Database design](DATABASE.md) · [Development guide](DEVELOPMENT.md)
