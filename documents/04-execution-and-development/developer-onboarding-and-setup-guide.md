# Developer Onboarding & Environment Setup Guide

> **Phase:** 4. Execution & Development  
> **Owner:** Engineering Lead / Platform Team  
> **Audience:** New Engineers, Contributors  
> **When to Use:** Maintained throughout development so any developer can set up locally, run tests, and submit a PR within 30 minutes.

---

## 1. Prerequisites & Tooling

- **Required Runtimes / Tools:** Git, Python `3.10+`, Node.js `20 LTS` (`npm`), Docker Desktop (for local MySQL 8.0 `kocoten/smart-museum-db:v1`).
- **Required Configuration:** Local `.env` in `MVP/backend/` (copied from `MVP/backend/.env.example`) with a 64-hex-character `JWT_SECRET_KEY`, `DATABASE_URL`, and optional Supabase / OpenRouter / PayOS keys (see [`02-architecture-and-mapping/System-Architecture.md`](../11-archive/System-Architecture.md) Section 4).

---

## 2. Quick Start (Local Setup)

### 2.1 Start MySQL 8.0 via Docker (`MVP/backend/README.md`)
```powershell
docker pull kocoten/smart-museum-db:v1
docker run -d -p 3306:3306 --name smart_museum_db `
  -e MYSQL_ROOT_PASSWORD=root_secure_pass_123 `
  -e MYSQL_USER=museum_app_user `
  -e MYSQL_PASSWORD=app_password_456 `
  -e MYSQL_DATABASE=smart_museum `
  kocoten/smart-museum-db:v1
```

### 2.2 Backend Setup (`MVP/backend`)
```powershell
cd MVP\backend
python -m pip install -r requirements.txt
Copy-Item .env.example .env
python -c "from pathlib import Path; import secrets; p=Path('.env'); text=p.read_text(encoding='utf-8'); p.write_text(text.replace('JWT_SECRET_KEY=', 'JWT_SECRET_KEY='+secrets.token_hex(32)), encoding='utf-8')"
$env:DATABASE_URL = "mysql+pymysql://museum_app_user:app_password_456@localhost:3306/smart_museum"
$env:ENVIRONMENT = "development"
$env:CORS_ORIGINS = "http://localhost:5173,http://127.0.0.1:5173"
python -m uvicorn app.main:app --reload --port 8000
```
- Swagger UI: `http://localhost:8000/docs`

### 2.3 Frontend Setup (`MVP/frontend`)
```powershell
cd MVP\frontend
npm install
$env:VITE_API_BASE_URL = "http://localhost:8000"
npm run dev
```

---

## 3. Repository Structure & Key Commands

```text
├── MVP/
│   ├── backend/
│   │   ├── app/          # FastAPI 3-tier app (controllers, services, repositories, integrations)
│   │   ├── scripts/      # mysql_schema.sql, seed scripts, check_architecture.py, check_sise_rules.py
│   │   └── tests/        # pytest unit suites
│   └── frontend/
│       ├── src/          # React 18 + Vite + Tailwind + Leaflet (views, components, hooks, api)
│       └── scripts/      # check_frontend_rules.js
├── documents/            # Project documentation hub
└── .github/workflows/    # CI/CD pipelines (ci.yml, cd.yml)
```

| Task | Command |
| :--- | :--- |
| **Backend unit tests (`>= 80%` cov)** | `cd MVP/backend && python -m pytest --cov=app --cov-report=term-missing --cov-fail-under=80` |
| **Backend lint, format & architecture** | `cd MVP/backend && ruff check . && black --check . && python scripts/check_architecture.py` |
| **Frontend tests & build** | `cd MVP/frontend && npx vitest run && npm run build` |
| **Frontend lint & domain rules** | `cd MVP/frontend && node scripts/check_frontend_rules.js && npm run lint` |

---

## 4. Coding Standards & Contribution Workflow

- **Branching Strategy:** `main` + feature branches (e.g., `feature/...` per `dev-rules.md` Section 1.5).
- **Commit & PR Rules:** Passing `.github/workflows/ci.yml` quality gate (Gitleaks, Ruff, Black, AST 3-tier check, MySQL 8.0 DDL check, Pytest `>= 80%`, `check_frontend_rules.js`, ESLint, Vitest, Vite build).
- **Coding Conventions:** Strict 3-tier separation (`Controller -> Service -> Repository`), SISE rules ($M \le 6, K \le 2$) in [`refactor-rules.md`](../11-archive/refactor-rules.md), and guardrail tags (`# SECURITY-INVARIANT`, `# PERF-CRITICAL`, `# FALLBACK-LOGIC`) in [`dev-rules.md`](../11-archive/dev-rules.md).

---

## 5. Common Setup Issues & Troubleshooting `[Optional]`

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| Backend refuses to start on `uvicorn` | `JWT_SECRET_KEY` missing or not 64 hex chars | Run the `secrets.token_hex(32)` snippet in Section 2.2 to populate `.env`. |
| Backend tests fail on DB connection | Docker MySQL container not running or `DATABASE_URL` unset | Start `smart_museum_db` container and export `$env:DATABASE_URL`. |
| Mock payment/checkout routes return `404` | `ENVIRONMENT` defaults to `production` | Set `$env:ENVIRONMENT = "development"` for local mock/sandbox testing only. |

---

## Quality Checklist
- [x] Setup steps match `MVP/backend/README.md` and `.github/workflows/ci.yml`.
- [x] `MVP/backend/.env.example` documents required environment variables without real secrets.
- [x] Test, lint, and build commands are accurate.

## References
- [`MVP/backend/README.md`](../../MVP/backend/README.md)
- [`04-infrastructure-and-setup/Database-Setup.md`](../10-infrastructure-and-setup/Database-Setup.md)
- [`04-infrastructure-and-setup/Payment-Setup.md`](../10-infrastructure-and-setup/Payment-Setup.md)
- [`04-infrastructure-and-setup/Translation-Setup.md`](../10-infrastructure-and-setup/Translation-Setup.md)
- [`03-guidelines/dev-rules.md`](../11-archive/dev-rules.md)
