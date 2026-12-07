# Local Development Guide

This guide covers the default local setup: a standard PostgreSQL instance on port `5432`, the API on `5000`, and Vite on `5173`. Configuration can be changed through the environment variables described below.

## 1. Prerequisites

| Tool | Minimum | Check |
| --- | --- | --- |
| Node.js | 18+ | `node --version` |
| npm | bundled with Node | `npm --version` |
| PostgreSQL | 14+ | `psql --version` |
| `psql` or pgAdmin | any recent version | `psql --version` |

## 2. First-time setup

### Create the database

```bash
createdb eldercare_connect
psql -d eldercare_connect -f backend/schema.sql
```

In pgAdmin: right-click **Databases → Create → Database**, name it `eldercare_connect`, open its **Query Tool**, paste the contents of `backend/schema.sql` and run it.

### Configure the backend

```bash
cd backend
cp .env.example .env          # macOS/Linux
copy .env.example .env        # Windows PowerShell
npm install
```

Edit `backend/.env`:

```ini
PORT=5000
DATABASE_URL=postgresql://postgres:your-password@localhost:5432/eldercare_connect
JWT_SECRET=a-long-random-string-only-used-locally
CLIENT_ORIGIN=http://localhost:5173
```

Generate a strong `JWT_SECRET`, for example:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

### Configure the frontend

```bash
cd ../frontend
npm install
```

`frontend/.env` is optional:

```ini
VITE_API_URL=http://localhost:5000
```

## 3. Running the application

Use two terminals.

**Terminal 1 — API**

```bash
cd backend
npm run dev
```

Nodemon starts `src/server.js` and reloads it on changes. Expected output:

```text
ElderCare Connect API running on http://localhost:5000
```

**Terminal 2 — Frontend**

```bash
cd frontend
npm run dev
```

Expected output includes:

```text
VITE v5.x.x  ready in ... ms
➜  Local:   http://localhost:5173/
```

Open <http://localhost:5173> and register an account.

### Production-style commands

```bash
# backend
cd backend && npm start

# frontend (build + serve)
cd frontend && npm run build && npm run preview
```

## 4. Verification checklist

```bash
# 1. API is alive
curl http://localhost:5000/api/health
# {"status":"ok","service":"ElderCare Connect API"}

# 2. Schema is loaded
psql -d eldercare_connect -c "\dt"
# care_requests | users | vital_records

# 3. Register, then log in through the UI
# 4. Create a care request and confirm it appears in the dashboard
```

## 5. Working with roles

New accounts always receive `FAMILY`. To create local staff accounts for testing, register normally and then promote the rows:

```sql
UPDATE users SET role = 'CAREGIVER' WHERE email = 'caregiver@example.com';
UPDATE users SET role = 'DOCTOR'    WHERE email = 'doctor@example.com';
UPDATE users SET role = 'ADMIN'     WHERE email = 'admin@example.com';
```

Log out and back in after changing a role — the role is embedded in the JWT, so the token must be refreshed.

Useful inspection queries:

```sql
SELECT id, name, email, role FROM users ORDER BY id;

SELECT id, patient_name, status, family_id, caregiver_id
FROM care_requests ORDER BY created_at DESC;

SELECT id, patient_name, heart_rate, spo2, recorded_by
FROM vital_records ORDER BY created_at DESC LIMIT 20;
```

## 6. Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| UI shows "Could not connect. Start the backend and check PostgreSQL." | API not running or wrong `VITE_API_URL` | Start backend; confirm `frontend/.env` points to `http://localhost:5000` |
| `ECONNREFUSED :5000` | Backend not listening | Run `npm run dev` in `backend/` |
| `password authentication failed for user "postgres"` | Wrong password in `DATABASE_URL` | Correct the PostgreSQL password or user in `backend/.env` |
| `relation "users" does not exist` | Schema not applied | Run `psql -d eldercare_connect -f backend/schema.sql` |
| CORS error in browser console | Origin mismatch | Open `http://localhost:5173` and set `CLIENT_ORIGIN` to that exact URL |
| `Invalid or expired token` | JWT expired or secret changed | Sign in again; keep `JWT_SECRET` stable |
| `Insufficient permissions` | Role lacks access to endpoint | Promote the account with SQL and log in again |
| Vite loads a blank page | Frontend build/runtime error | Check the browser console; verify dependencies with `npm install` |

## 7. Code layout and conventions

- `backend/src/server.js` defines all routes; keep new endpoints close to related ones.
- `backend/src/auth.js` provides `auth` and `allow(...roles)` middleware.
- `backend/src/db.js` exports the shared `pg.Pool` wrapper; use `db.query(text, params)` with placeholders.
- `frontend/src/main.jsx` is the entire SPA; `frontend/src/style.css` holds all styles.
- Never commit `.env` files. Only `.env.example` is tracked.
- Do not change the database schema casually — see [DATABASE.md](DATABASE.md#9-schema-management-and-caveats) for migration caveats.

## 8. Recommended test flow

1. Register `family@example.com` → confirm `FAMILY` role in the UI.
2. Create a care request → verify `status: PENDING`.
3. Promote `caregiver@example.com` to `CAREGIVER`, log in as that user, and confirm all requests are visible.
4. Promote `admin@example.com` to `ADMIN`, assign the caregiver to the request, and confirm `status: ASSIGNED`.
5. As the caregiver, set status `IN_PROGRESS` and add a vitals entry.
6. Confirm the family account can still see only its own requests and the updated counters.

## 9. Reminder

This is a portfolio demo. Use synthetic names and measurements only — never real patient data.

---

Related documents: [README](../README.md) · [System design](ARCHITECTURE.md) · [Database design](DATABASE.md) · [API reference](API.md)
