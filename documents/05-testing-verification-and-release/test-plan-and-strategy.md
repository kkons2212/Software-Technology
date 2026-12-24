# Test Plan & Test Strategy

> **Phase:** 5. Testing, Verification & Release  
> **Owner:** QA Lead / Engineering Lead  
> **Audience:** QA, Developers, Product Owner, Release Manager  
> **When to Use:** Before test execution to align on test scope, test levels, environments, entry/exit criteria, and defect triage.

---

## 1. Overview & Scope

| Field | Value |
| :--- | :--- |
| **Project / Release** | Cu Chi Tunnels Smart Multilingual Audio Guide & Interactive Map System (`MVP`) |
| **QA Owner** | `[Name]` |
| **Related PRD / Spec** | [`01-requirements/PRD.md`](../11-archive/PRD.md), [`05-tasks-and-sprints/tasks.md`](../11-archive/tasks.md) |
| **Status** | `[Draft \| Approved]` |

- **In-Scope:** Backend FastAPI 3-tier modules (`MVP/backend/app/`), MySQL 8.0 DDL (`scripts/mysql_schema.sql`), Frontend React/Leaflet modules (`MVP/frontend/src/`), and static architecture/SISE/lint gates covering `UC-01`–`UC-06`.
- **Out-of-Scope:** Removed legacy Use Cases (`10-archive/UC-07(removed).md`, `10-archive/UC-08(removed).md`) and third-party external service internals (PayOS, PayPal, Render OPUS-MT, OpenRouter, Edge-TTS, OSRM—mocked in unit tests).

---

## 2. Test Levels & Strategy

| Level | Scope | Ownership | Automation Tooling | Target Gate |
| :--- | :--- | :--- | :--- | :--- |
| **Unit (Backend)** | 1-to-1 per service, repository, controller & integration (`MVP/backend/tests/unit/`) | Developers | `pytest` + `pytest-cov` | `100% pass & >= 80% coverage on CI` |
| **Unit (Frontend)** | 1-to-1 per view, hook, component & API client (`MVP/frontend/src/**/__tests__/`) | Developers | `Vitest` (`npx vitest run`) | `100% pass on CI` |
| **Schema & Static Analysis** | MySQL 8.0 DDL, 3-tier AST boundaries, SISE rules, formatting, secrets | Developers / CI | `mysql`, `check_architecture.py`, `check_sise_rules.py`, `check_frontend_rules.js`, `ruff`, `black`, `eslint`, `gitleaks` | `100% pass on CI` |

---

## 3. Test Environments & Test Data

- **Environments:**
  - **Local Dev:** Docker MySQL 8.0 (`kocoten/smart-museum-db:v1`), local FastAPI (`ENVIRONMENT=development` for PayPal mock/sandbox), Vite dev server.
  - **CI Ephemeral (`.github/workflows/ci.yml`):** Ubuntu runner with `mysql:8.0` service container initialized from `scripts/mysql_schema.sql`.
- **Test Data Strategy:** Isolated per-test transactions rolled back after each test (`MVP/backend/tests/conftest.py`) and seed scripts (`seed_admin.py`, `seed_data.sql`, `seed_month_telemetry.py`, `seed_triggers.py`).

---

## 4. Entry & Exit Criteria

- **Entry Criteria:** Code adheres to 3-tier architecture and SISE rules ($M \le 6, K \le 2$); paired 1-to-1 unit tests written per `tasks.md` / `refactor-tasks.md`.
- **Exit Criteria (CI Release Gate — `.github/workflows/ci.yml`):**
  - [x] `security-scan` (Gitleaks) passes.
  - [x] `backend-compile-and-lint` (compileall, Ruff, Black, `check_architecture.py`) passes.
  - [x] `backend-test` (MySQL 8.0 DDL + `pytest --cov=app --cov-fail-under=80`) passes.
  - [x] `frontend-compile-and-lint` (`check_frontend_rules.js`, ESLint) passes.
  - [x] `frontend-test-and-build` (`vitest run`, `npm run build`) passes.

---

## 5. Defect Triage & Severity Definitions

| Severity | Definition | SLA / Target Fix |
| :--- | :--- | :--- |
| **P0 — Blocker** | `[System down, data loss, or security breach; no workaround]` | `[Immediate (blocks release)]` |
| **P1 — Critical** | `[Core workflow broken; major customer impact]` | `[Fix before release]` |
| **P2 — Major** | `[Non-critical bug with acceptable workaround]` | `[Next sprint / patch]` |
| **P3 — Minor** | `[Cosmetic or low-impact edge case]` | `[Backlog]` |

---

## Quality Checklist
- [x] Unit, schema, and static analysis levels have clear owners and automation targets matching CI.
- [x] Environments and isolated transaction test data strategy are documented.
- [ ] Formal defect triage SLAs agreed if needed beyond CI gates.

## References
- [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml)
- [`05-tasks-and-sprints/tasks.md`](../11-archive/tasks.md)
- [`05-tasks-and-sprints/refactor-tasks.md`](../11-archive/refactor-tasks.md)
- [`MVP/backend/README.md`](../../MVP/backend/README.md)
