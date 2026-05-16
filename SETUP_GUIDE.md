# WeCareForYou — Complete Setup Guide (Backend + UI)

The one detailed guide for running this project: **with Docker** and
**locally without Docker**, every command explained.

- **Backend:** `server-sql/` — Express + Sequelize + **MySQL**
- **Frontend:** `client/` — Angular 19 + Bootstrap 5
- Backend → port **5000**, UI → port **4200**

```
wecareforyou-ui-sql/
├── client/        # Angular UI
└── server-sql/    # MySQL API + docker-compose.yml
```

---

## 0. Prerequisites

| Path | Needs |
|------|-------|
| Docker setup | Docker Desktop (running) |
| Local setup  | Node.js 18+ & npm, and a MySQL 8 database |

- **Windows:** use **Git Bash** for the commands (PowerShell blocks the
  `npm.ps1`/`npx.ps1` shims). Or substitute `npm.cmd` / `npx.cmd`.
- Get the code:
  ```bash
  git clone https://github.com/shreyas-rp/wecareforyou-ui-sql.git
  cd wecareforyou-ui-sql
  ```

---

# PATH A — With Docker (recommended)

Brings up MySQL + the seed + API + UI together. Nothing to install but Docker.

### A1. Start the whole stack

```bash
cd server-sql
docker compose up --build
```

That's it. Compose builds and runs 4 services:

| Service      | Role | Notes |
|--------------|------|-------|
| `db`         | MySQL 8 | data persists in the `mysql-data` volume |
| `seed-sql`   | one-shot seeding | runs `seed:all`, then **exits 0** (normal) |
| `server-sql` | the API | http://localhost:5000 — starts after seed succeeds |
| `client`     | the UI  | http://localhost:4200 |

### A2. Watch it come up

In a second terminal (from `server-sql/`):

```bash
docker compose ps                   # all services + health
docker compose logs -f server-sql   # API logs
docker compose logs seed-sql        # seed output
```

Healthy = `server-sql` logs:
```
info: MySQL connected.
info: Schema synced (sequelize.sync).
info: WeCareForYou API (MySQL) listening on http://localhost:5000 (production)
```

### A3. Use it

Open <http://localhost:4200> and log in (see **Demo logins** below).

### A4. Manage / stop

```bash
docker compose up --build -d        # run in background
docker compose down                 # stop, keep data
docker compose down -v              # stop AND wipe the DB volume
JWT_SECRET=$(openssl rand -hex 32) docker compose up --build   # real secret
```

---

# PATH B — Local, without Docker

You run Node yourself and point it at a MySQL you provide.

### B1. Get a MySQL database (pick one)

**Option 1 — MySQL only in Docker (app stays local):**
```bash
docker run -d --name wecare-mysql \
  -e MYSQL_ROOT_PASSWORD=wecare \
  -e MYSQL_DATABASE=wecareforyou \
  -p 3306:3306 mysql:8
docker logs -f wecare-mysql        # wait for "ready for connections"
```

**Option 2 — Locally installed MySQL:**
Install MySQL 8 Community Server, start it, then:
```sql
CREATE DATABASE wecareforyou;
```

**Option 3 — Managed MySQL** (RDS, PlanetScale, etc.): just note the
host / user / password / db name.

### B2. Configure the backend

```bash
cd server-sql
cp .env.example .env
```

Edit `server-sql/.env`:

```
PORT=5000
NODE_ENV=development

DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=wecareforyou
DB_USER=root
DB_PASSWORD=wecare
DB_SYNC=true                 # auto-creates/updates tables from models

JWT_SECRET=any-long-random-string
CLIENT_ORIGIN=http://localhost:4200
```

> Or use one line instead of the `DB_*` block:
> `DATABASE_URL=mysql://root:wecare@127.0.0.1:3306/wecareforyou`

Generate a strong secret:
```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

### B3. Install, seed, run the backend

```bash
npm install
npm run seed:all      # creates tables + doctors for every specialization + patients
npm run dev           # API → http://localhost:5000 (auto-reload)
```

### B4. Run the UI (second terminal)

```bash
cd client
npm install
npm start             # UI → http://localhost:4200
```

The UI calls `http://localhost:5000/api` (set in
`client/src/app/core/api.config.ts`) — no change needed.

---

## Scripts reference (run inside `server-sql/`)

| Command            | Purpose |
|--------------------|---------|
| `npm run dev`      | Start API with nodemon (auto-reload) — development |
| `npm start`        | Start API with plain `node` — production style |
| `npm run seed`     | Light seed: catalogs + demo admin/doctor/patient + a few named doctors |
| `npm run seed:all` | **Full seed (recommended), idempotent:** catalogs + admin + 3 doctors per specialization + 12 patients |

Seeds connect to MySQL directly and exit — run them before or while the API
runs. `seed:all` never duplicates, so re-running is safe.

UI (inside `client/`): `npm start` (dev server), `npm run build`
(production build → `client/dist/`).

---

## Verify everything works

**1. API health:**
```bash
curl http://localhost:5000/api/health
# {"success":true,"message":"WeCareForYou API (MySQL) is running."}
```

**2. Login works (returns a token):**
```bash
curl -s -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@wecareforyou.com","password":"Admin@123"}'
# {"success":true,"message":"Signed in successfully.","token":"...","user":{...}}
```

**3. UI:** open <http://localhost:4200> and sign in with a demo account.

### Demo logins (after seeding)

| Role    | Email                            | Password    |
|---------|----------------------------------|-------------|
| Admin   | `admin@wecareforyou.com`         | `Admin@123`   |
| Doctor  | `cardiology.1@wecareforyou.com`  | `Doctor@123`  |
| Patient | `patient@wecareforyou.com`       | `Patient@123` |

Doctor email pattern after `seed:all`:
`<specialization>.<1-3>@wecareforyou.com` (specialization lowercased,
spaces → `-`), e.g. `general-medicine.2@wecareforyou.com`.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `no configuration file provided: not found` | Run `docker compose` from inside `server-sql/`. |
| `Conflict ... container name "/wecare-..." already in use` | Old containers: `docker rm -f wecare-mysql wecare-server-sql wecare-client-sql wecare-seed-sql`, then `docker compose up --build`. |
| `EADDRINUSE :::5000` | Another backend is on port 5000. Stop it first. |
| `docker compose logs server-sql` empty but healthy | Rebuild so the stdout logger applies: `docker compose up --build`. |
| Local API: `ECONNREFUSED` / can't reach DB | MySQL not ready, or wrong `DB_*`. Wait for "ready for connections"; recheck `.env`. |
| Local API: `Access denied for user` | `DB_USER`/`DB_PASSWORD` don't match how MySQL was started. |
| `seed-sql` shows "exited (0)" | Expected — one-shot job, not a crash. |
| Login says "Invalid email or password" | Check exact email/casing; passwords are case-sensitive (`Admin@123`). The app trims stray spaces automatically. |

---

## TL;DR

```bash
# With Docker
cd server-sql && docker compose up --build

# Without Docker (MySQL already running on :3306)
cd server-sql && cp .env.example .env      # set DB_* + JWT_SECRET
npm install && npm run seed:all && npm run dev
cd ../client && npm install && npm start
```

UI → http://localhost:4200 · API → http://localhost:5000
