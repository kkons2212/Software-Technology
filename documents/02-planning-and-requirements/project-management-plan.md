# Project Management Plan (PMP)

> **Phase:** 2. Planning & Requirements  
> **Owner:** Project Manager  
> **Audience:** Project Sponsor, Delivery Leads, Cross-Functional Teams  
> **When to Use:** After Charter approval to define how scope, schedule, budget, quality, risks, and communications will be managed.

---

## 1. Document Control & Purpose

| Field | Value |
| :--- | :--- |
| **Project Name** | Cu Chi Tunnels Smart Multilingual Audio Guide & Interactive Map System (`smart-museum`) |
| **Project Manager** | `[Name]` |
| **Delivery Methodology** | Agile / Sprint WBS (User Story driven, 1-to-1 unit test DoD) |
| **Version / Status** | `[1.0 — Draft \| Approved]` |
| **Date** | `[YYYY-MM-DD]` |

- **Purpose:** Define the execution, quality, configuration, and technical governance baseline for delivering the Cu Chi Tunnels Smart Audio Guide System, linked to the [Project Charter](../01-initiation-and-discovery/project-charter.md).

---

## 2. Scope & Baseline Deliverables

- **Scope Summary:** Deliver a 2-actor web platform (`VisitorApp` mobile PWA + `AdminPortal` desktop web app) covering `UC-01`–`UC-06` (interactive map & GPS audio tour, multi-admin auth, POI & geofence catalog, AI translation & Edge-TTS pipeline, telemetry & health monitoring, and VietQR/PayPal 24h session payments). Excludes removed legacy cases (`UC-07`, `UC-08`) and native app store builds.
- **Baseline References:**
  - Business / Product Requirements: [`business-requirements-document.md`](./business-requirements-document.md) / [`product-requirements-document.md`](./product-requirements-document.md) / [`01-requirements/PRD.md`](../11-archive/PRD.md)
  - Work Breakdown & Schedule: [`work-breakdown-structure-and-schedule.md`](./work-breakdown-structure-and-schedule.md) / [`05-tasks-and-sprints/tasks.md`](../11-archive/tasks.md)

---

## 3. Schedule & Milestone Baseline

| Phase / Milestone | Exit Criteria | Target Date | Owner |
| :--- | :--- | :--- | :--- |
| **Initiation** | Project Charter approved | `[YYYY-MM-DD]` | `[Sponsor / PM]` |
| **Planning & Design** | PRD, Architecture, and Test Plan signed off | `[YYYY-MM-DD]` | `[PO / Tech Lead]` |
| **Execution / Build** | 23 User Stories (92 tasks) + 31 SISE refactoring tasks complete; CI gates passing | `[YYYY-MM-DD]` | `[Tech Lead]` |
| **Testing & Release** | Unit tests ($\ge 80\%$ coverage), CI quality gate green, Render/Vercel production deploy verified | `[YYYY-MM-DD]` | `[QA Lead / PM]` |
| **Closure** | Handover and retrospective complete | `[YYYY-MM-DD]` | `[PM]` |

---

## 4. Resource & Communication Management

### 4.1 Core Team Allocation
| Role | Assigned / Needed | Allocation (%) | Responsibilities |
| :--- | :--- | :---: | :--- |
| **Project Manager** | `[Name]` | `[50%]` | `[Planning, tracking, risk & stakeholder mgmt]` |
| **Tech Lead** | `[Name]` | `[100%]` | `[Architecture, code quality, technical delivery]` |
| **Developers / QA** | `[N FTEs]` | `[100%]` | `[Implementation, automated & manual testing]` |

### 4.2 Communication Cadence
| Forum | Frequency | Audience | Owner | Output |
| :--- | :--- | :--- | :--- | :--- |
| **Team Standup / Sync** | `[Daily / 3x week]` | `[Core team]` | `[PM / Tech Lead]` | `[Blockers & daily plan]` |
| **Status Report** | `[Weekly]` | `[Sponsors & stakeholders]` | `[PM]` | `[RAG status, milestones, risks]` |
| **Steering Review** | `[Bi-weekly / Monthly]` | `[Executive Sponsor]` | `[PM]` | `[Decisions & escalations]` |

---

## 5. Quality, Risk & Change Control

- **Quality Management:**
  - Mandatory 3-tier architecture (`Controller -> Service -> Repository`) and SISE compliance ($M \le 6, K \le 2$) enforced via `MVP/backend/scripts/check_architecture.py` and `check_sise_rules.py`.
  - Automated GitHub Actions CI pipeline (`.github/workflows/ci.yml`) running Gitleaks secret scanning, Python bytecode compile, Ruff & Black checks, MySQL 8.0 DDL verification, `pytest` ($\ge 80\%$ coverage gate), `check_frontend_rules.js`, ESLint, Vitest, and Vite production build.
  - 1-to-1 unit test Definition of Done (DoD) per module/component as specified in `dev-rules.md` and `tasks.md`.
- **Risk Management:** `[Tracked in the RAID Log; reviewed weekly.]`
- **Change Management:** `[Any change to baseline scope, budget, or milestone dates requires a Change Request and Change Control Board / Sponsor approval.]`

---

## 6. Budget & Cost Baseline `[Optional]`
> **Use when:** Managing a formal project budget, CapEx/OpEx split, or vendor spend.

| Cost Category | Planned Budget | Tracking Cadence | Variance Threshold |
| :--- | :--- | :--- | :--- |
| **Cloud Infrastructure (Vercel, Render, Aiven, Supabase)** | `$0/mo (Free / Hobby Tiers)` | `[Monthly]` | `[N/A]` |
| **AI Translation & TTS (Render OPUS-MT, OpenRouter free, Edge-TTS)** | `$0/mo (Free Tiers)` | `[Monthly]` | `[N/A]` |

## 7. Procurement & Configuration Management `[Optional]`
> **Use when:** The project involves third-party vendors, regulated environments, or strict version/release baselines.

- **Procurement Strategy:** [`procurement-and-vendor-management-plan.md`](./procurement-and-vendor-management-plan.md)
- **Configuration & Branching:** Feature branches (`feature/...`) merged to `main` via Pull Requests gated by `.github/workflows/ci.yml`; commits follow repository conventions (`dev-rules.md` Section 1.5); pushes to `main` trigger gated Render production deployment (`deploy-production` job) and Vercel deployment.

---

## 8. Approval & Sign-Off

| Role | Name | Date |
| :--- | :--- | :--- |
| **Project Sponsor** | `[Name]` | `[YYYY-MM-DD]` |
| **Project Manager** | `[Name]` | `[YYYY-MM-DD]` |

---

## Quality Checklist
- [x] Delivery methodology, phase gates, and exit criteria are defined.
- [ ] Communication cadence and status reporting owners are agreed.
- [ ] Change control process for scope/schedule/budget is explicit.
- [x] Links to WBS, BRD/PRD, and Procurement Plan are included.

## References
- [`05-tasks-and-sprints/tasks.md`](../11-archive/tasks.md)
- [`03-guidelines/dev-rules.md`](../11-archive/dev-rules.md)
- [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml)
