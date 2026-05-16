# WeCareForYou — UI + SQL

A role-based healthcare platform (appointment booking, e-records, doctor
consultations with prescriptions, admin management). This repository
contains the **Angular UI** and the **MySQL/Sequelize backend**, kept as two
independent top-level folders.

```
.
├── client/      # Angular 19 + Bootstrap 5 SPA
└── server-sql/  # Express + Sequelize + MySQL API (+ its own docker-compose)
```

- **UI** → http://localhost:4200
- **API** → http://localhost:5000  (REST, JWT, role-based: admin/doctor/patient)

The backend exposes SQL `id` as `_id`, so the UI talks to it unchanged.

---

## Quick start

### With Docker (easiest — brings up MySQL + seed + API + UI)

```bash
cd server-sql
docker compose up --build
```

Open <http://localhost:4200>.

### Without Docker

1. Provide a MySQL database (local install, or
   `docker run -d -e MYSQL_ROOT_PASSWORD=wecare -e MYSQL_DATABASE=wecareforyou -p 3306:3306 mysql:8`).
2. Backend:
   ```bash
   cd server-sql
   cp .env.example .env        # set DB_* + JWT_SECRET
   npm install
   npm run seed:all            # tables + doctors for every specialization + patients
   npm run dev                 # http://localhost:5000
   ```
3. UI (second terminal):
   ```bash
   cd client
   npm install
   npm start                   # http://localhost:4200
   ```

**Full step-by-step guide (Docker & local, all scripts):**
[`SETUP_GUIDE.md`](SETUP_GUIDE.md) · backend-specific notes:
[`server-sql/SETUP.md`](server-sql/SETUP.md).

---

## Demo logins (after seeding)

| Role    | Email                            | Password    |
|---------|----------------------------------|-------------|
| Admin   | `admin@wecareforyou.com`         | `Admin@123`   |
| Doctor  | `cardiology.1@wecareforyou.com`  | `Doctor@123`  |
| Patient | `patient@wecareforyou.com`       | `Patient@123` |

Doctor email pattern after `seed:all`:
`<specialization>.<1-3>@wecareforyou.com` (specialization lowercased,
spaces → `-`).

---

## License

MIT.
