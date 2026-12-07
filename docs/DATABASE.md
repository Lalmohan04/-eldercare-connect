# Database Design

ElderCare Connect uses PostgreSQL as its single source of truth. The schema is defined in [`backend/schema.sql`](../backend/schema.sql) and is idempotent: every object uses `IF NOT EXISTS`, so the file can be re-run safely.

## 1. Entity-relationship model

```mermaid
erDiagram
    USERS ||--o{ CARE_REQUESTS : "family_id (owner)"
    USERS ||--o{ CARE_REQUESTS : "caregiver_id (assignee)"
    USERS ||--o{ VITAL_RECORDS : "recorded_by"

    USERS {
        serial id PK
        varchar name
        varchar email UK
        text password_hash
        varchar role
        timestamptz created_at
    }
    CARE_REQUESTS {
        serial id PK
        varchar patient_name
        varchar service_type
        date preferred_date
        text address
        text notes
        varchar status
        integer family_id FK
        integer caregiver_id FK
        timestamptz created_at
    }
    VITAL_RECORDS {
        serial id PK
        varchar patient_name
        integer systolic
        integer diastolic
        integer heart_rate
        integer spo2
        text notes
        integer recorded_by FK
        timestamptz created_at
    }
```

A `users` row can participate in the same `care_requests` table in **two different roles** — as the owning family (`family_id`) and as the assigned caregiver (`caregiver_id`). `vital_records` links back to the user who recorded the entry.

## 2. Relationship reference

| Parent | Child | Foreign key | Cardinality | `ON DELETE` | Meaning |
| --- | --- | --- | --- | --- | --- |
| `users` | `care_requests` | `family_id` | 1 → 0..N | `CASCADE` | A family owns zero or more requests; deleting the family deletes their requests |
| `users` | `care_requests` | `caregiver_id` | 1 → 0..N | `SET NULL` | A caregiver may be assigned to many requests; deleting the caregiver leaves requests unassigned |
| `users` | `vital_records` | `recorded_by` | 1 → 0..N | default `NO ACTION` | A user records zero or more vital entries; a user with vitals cannot be deleted until those rows are handled |

`family_id` is `NOT NULL`; `caregiver_id` is nullable because a new request has no caregiver yet.

## 3. Table: `users`

Stores account identity, authentication data and role.

| Column | Type | Nullable | Default | Constraints / notes |
| --- | --- | --- | --- | --- |
| `id` | `SERIAL` | No | sequence | Primary key |
| `name` | `VARCHAR(120)` | No | — | Display name |
| `email` | `VARCHAR(180)` | No | — | `UNIQUE`; lowercased by the API before insert/query |
| `password_hash` | `TEXT` | No | — | bcrypt hash (cost 12); never returned by the API |
| `role` | `VARCHAR(20)` | No | `'FAMILY'` | `CHECK (role IN ('FAMILY','CAREGIVER','DOCTOR','ADMIN'))` |
| `created_at` | `TIMESTAMPTZ` | No | `NOW()` | Registration timestamp |

**Allowed roles:** `FAMILY`, `CAREGIVER`, `DOCTOR`, `ADMIN`. Self-registration always inserts the default `FAMILY`; the API ignores any `role` field sent by a client.

## 4. Table: `care_requests`

Stores home-care visit requests and their assignment/status.

| Column | Type | Nullable | Default | Constraints / notes |
| --- | --- | --- | --- | --- |
| `id` | `SERIAL` | No | sequence | Primary key |
| `patient_name` | `VARCHAR(120)` | No | — | Free-text patient identifier (synthetic data) |
| `service_type` | `VARCHAR(80)` | No | — | e.g. `Nursing visit`, `Physiotherapy` |
| `preferred_date` | `DATE` | No | — | Requested visit date |
| `address` | `TEXT` | No | — | Visit address |
| `notes` | `TEXT` | Yes | `''` | Optional free text |
| `status` | `VARCHAR(24)` | No | `'PENDING'` | `CHECK (status IN ('PENDING','ASSIGNED','IN_PROGRESS','COMPLETED','CANCELLED'))` |
| `family_id` | `INTEGER` | No | — | FK → `users(id)`, `ON DELETE CASCADE` |
| `caregiver_id` | `INTEGER` | Yes | `NULL` | FK → `users(id)`, `ON DELETE SET NULL`; must reference a user with `role='CAREGIVER'` (enforced in the API) |
| `created_at` | `TIMESTAMPTZ` | No | `NOW()` | Creation timestamp |

**Status values:** `PENDING` → `ASSIGNED` → `IN_PROGRESS` → `COMPLETED`, with `CANCELLED` available as an alternative terminal state. The database constrains the value set but not the transition; the API validates only the target status on update.

## 5. Table: `vital_records`

Stores patient measurements recorded by staff.

| Column | Type | Nullable | Default | Constraints / notes |
| --- | --- | --- | --- | --- |
| `id` | `SERIAL` | No | sequence | Primary key |
| `patient_name` | `VARCHAR(120)` | No | — | Free text; not linked to `care_requests.patient_name` |
| `systolic` | `INTEGER` | Yes | `NULL` | Optional; no range check |
| `diastolic` | `INTEGER` | Yes | `NULL` | Optional; no range check |
| `heart_rate` | `INTEGER` | Yes | `NULL` | Optional; no range check |
| `spo2` | `INTEGER` | Yes | `NULL` | Optional; no range check |
| `notes` | `TEXT` | Yes | `''` | Optional free text |
| `recorded_by` | `INTEGER` | No | — | FK → `users(id)`, default `NO ACTION` |
| `created_at` | `TIMESTAMPTZ` | No | `NOW()` | Measurement timestamp |

The API converts empty numeric inputs to `NULL`, so a row can contain only the fields that were actually supplied.

## 6. Indexes

| Index | Table / column | Purpose |
| --- | --- | --- |
| `idx_requests_family` | `care_requests(family_id)` | Speeds up the family-scoped request list and dashboard counts |
| `idx_requests_status` | `care_requests(status)` | Speeds up pending/completed filtering and counters |
| `idx_vitals_patient` | `vital_records(patient_name)` | Speeds up lookups by patient name |

Foreign-key columns `caregiver_id` and `recorded_by` are not indexed; they are not used as primary filters in the current MVP.

## 7. How the application uses the schema

### Authentication lookup

```sql
SELECT * FROM users WHERE email = $1;
```

Passwords are compared in application code with `bcrypt.compare`; the hash never leaves the API.

### Family-scoped request list

```sql
SELECT c.*, u.name AS family_name, g.name AS caregiver_name
FROM care_requests c
JOIN users u ON u.id = c.family_id
LEFT JOIN users g ON g.id = c.caregiver_id
WHERE c.family_id = $1
ORDER BY c.created_at DESC;
```

Staff roles run the same query without the `WHERE` clause.

### Caregiver assignment

```sql
SELECT id FROM users WHERE id = $1 AND role = 'CAREGIVER';
UPDATE care_requests
SET caregiver_id = $1, status = 'ASSIGNED'
WHERE id = $2
RETURNING *;
```

The role check is performed in the API because the database foreign key alone would accept any user.

### Dashboard counters

```sql
SELECT COUNT(*)::int AS n FROM care_requests [WHERE family_id = $1];
SELECT COUNT(*)::int AS n FROM care_requests ... AND status = 'PENDING';
SELECT COUNT(*)::int AS n FROM care_requests ... AND status = 'COMPLETED';
SELECT COUNT(*)::int AS n FROM vital_records;
```

The vital-record count is currently global for all roles.

## 8. Typical data lifecycle

1. A family account is created → `users` row with `role='FAMILY'`.
2. The family posts a care request → `care_requests` row with `status='PENDING'` and `family_id` taken from the JWT.
3. An admin registers a caregiver account → `users` row with `role='CAREGIVER'` (via manual role update).
4. The admin assigns the caregiver → `caregiver_id` populated and `status='ASSIGNED'`.
5. Staff advance the status → `IN_PROGRESS`, then `COMPLETED` (or `CANCELLED`).
6. Authorized staff insert `vital_records` rows linked to their `users.id`.
7. The SPA refreshes dashboard, requests and vitals after each mutation.

## 9. Schema management and caveats

- The schema is applied with `psql -d eldercare_connect -f backend/schema.sql` or through a pgAdmin Query Tool.
- Because every statement uses `IF NOT EXISTS`, the script cannot migrate an existing table's columns or constraints. Schema changes require explicit `ALTER TABLE` statements.
- `patient_name` is duplicated as free text in two tables; there is no dedicated patient entity in the MVP, so names are not canonicalized.
- `notes` columns default to an empty string but remain nullable.
- No `CHECK` constraints validate vital ranges (for example `0 <= spo2 <= 100`).
- Synthetic data only: do not store real patient information.

## 10. Possible evolutions

A production version would add a canonical `patients` table, row-level security or policy-based scoping, audit tables, explicit migration tooling, validation constraints for clinical values, and a safe admin workflow for role changes.

---

Related documents: [README](../README.md) · [System design](ARCHITECTURE.md) · [API reference](API.md) · [Development guide](DEVELOPMENT.md)
