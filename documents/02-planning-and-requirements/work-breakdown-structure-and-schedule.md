# Work Breakdown Structure (WBS) & Schedule

> **Phase:** 2. Planning & Requirements  
> **Owner:** Project Manager / Delivery Lead  
> **Audience:** Core Delivery Team, Project Sponsor  
> **When to Use:** During planning to decompose deliverables into work packages, sequence dependencies, and establish target dates.

---

## 1. Document Control & Overview

| Field | Value |
| :--- | :--- |
| **Project Name** | Cu Chi Tunnels Smart Multilingual Audio Guide & Interactive Map System |
| **Owner** | `[Project Manager]` |
| **Baseline Version** | `[1.0]` |
| **Last Updated** | `[YYYY-MM-DD]` |

---

## 2. Work Breakdown Structure (WBS)

> **Source Breakdown:** Derived from [`05-tasks-and-sprints/tasks.md`](../11-archive/tasks.md) (23 User Stories, 102 SP, 92 tasks) and [`05-tasks-and-sprints/refactor-tasks.md`](../11-archive/refactor-tasks.md) (7 Epics, 47 SP, 31 SISE refactoring tasks).

### `1.0` Initiation & Planning
- `1.1` Requirements & Use Cases (`PRD.md`, `UC-01`–`UC-06`)
- `1.2` Architecture, Database Schema & Code Mapping (`System-Architecture.md`, `Database-Schema-ERD.md`, `API-Documentation.md`)

### `2.0` Feature Epics (`tasks.md` — 92 Tasks / 102 SP)
- `2.1` **Epic 01 (`UC-01`):** Mobile Map, Automated Geofencing & Smart Navigation (`US 01.1`–`01.4` | 21 SP | 19 Tasks)
- `2.2` **Epic 02 (`UC-02`):** Administrative Authentication & Session Security (`US 02.1`–`02.3` | 10 SP | 12 Tasks)
- `2.3` **Epic 03 (`UC-03`):** POI Catalog, GPS Geofencing & Media Upload (`US 03.1`–`03.4` | 16 SP | 15 Tasks)
- `2.4` **Epic 04 (`UC-04`):** Automated AI Translation, Edge-TTS & Publishing (`US 04.1`–`04.4` | 19 SP | 16 Tasks)
- `2.5` **Epic 05 (`UC-05`):** Visitor Telemetry, Density Heatmap & Storage Health (`US 05.1`–`05.4` | 18 SP | 14 Tasks)
- `2.6` **Epic 06 (`UC-06`):** Digital Admission Payment & 24h Session Gating (`US 06.1`–`06.4` | 18 SP | 16 Tasks)

### `3.0` SISE Refactoring & Quality Hardening (`refactor-tasks.md` — 31 Tasks / 47 SP)
- `3.1` **REF-EPIC-01–06:** Layer 2 (Service) & Layer 3 (Repository/Integration) SISE Refactoring ($M \le 6, K \le 2$) + Paired Unit Tests (27 Tasks | 42 SP)
- `3.2` **REF-EPIC-07:** Infrastructure, ORM-DDL Defense & Control Flow CI Gates (4 Tasks | 5 SP)

---

## 3. Schedule & Work Package Matrix

| WBS ID | Work Package | Owner | Dependencies | Est. Effort | Start Date | Target Date | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| `2.1` | Epic 01: Interactive Map, GPS & Wayfinding (`UC-01`) | Frontend / Backend | `1.2` | `21 SP (19 Tasks)` | `[YYYY-MM-DD]` | `[YYYY-MM-DD]` | `Done (19/19)` |
| `2.2` | Epic 02: Admin Auth & Brute-Force Lockout (`UC-02`) | Backend / Frontend | `1.2` | `10 SP (12 Tasks)` | `[YYYY-MM-DD]` | `[YYYY-MM-DD]` | `Done (12/12)` |
| `2.3` | Epic 03: POI Catalog & Geofence Calibration (`UC-03`) | Backend / Frontend | `2.2` | `16 SP (15 Tasks)` | `[YYYY-MM-DD]` | `[YYYY-MM-DD]` | `Done (15/15)` |
| `2.4` | Epic 04: AI Translation & Edge-TTS Pipeline (`UC-04`) | Backend / Frontend | `2.3` | `19 SP (16 Tasks)` | `[YYYY-MM-DD]` | `[YYYY-MM-DD]` | `Done (16/16)` |
| `2.5` | Epic 05: Telemetry, Heatmap & Storage Health (`UC-05`) | Backend / Frontend | `2.1, 2.3` | `18 SP (14 Tasks)` | `[YYYY-MM-DD]` | `[YYYY-MM-DD]` | `Done (14/14)` |
| `2.6` | Epic 06: Digital Payment & 24h Session (`UC-06`) | Backend / Frontend | `2.1` | `18 SP (16 Tasks)` | `[YYYY-MM-DD]` | `[YYYY-MM-DD]` | `Done (16/16)` |
| `3.1–3.2` | SISE Refactoring & CI Quality Gates (`REF-EPIC-01`–`07`) | Backend / QA | `2.1–2.6` | `47 SP (31 Tasks)` | `[YYYY-MM-DD]` | `[YYYY-MM-DD]` | `Done (31/31)` |

---

## 4. Agile Backlog & Prioritization Mapping `[Optional]`
> **Use when:** Executing in sprints where WBS work packages map to Epics and Definition of Ready (DoR) criteria.

- **Prioritization Framework:** MoSCoW (`Must Have` / `Should Have` per User Story in `tasks.md`)
- **Definition of Done (DoD):** Code adheres to 3-tier architecture & SISE gates ($M \le 6, K \le 2$), 1-to-1 unit tests pass with $\ge 80\%$ coverage, and CI quality gate is green.

---

## Quality Checklist
- [x] 100% of in-scope deliverables are represented in the WBS.
- [x] Every work package has a clear owner/layer and effort estimate (Story Points / task count).
- [x] Dependencies between Epics are identified.
- [ ] Calendar dates are baselined.

## References
- [`05-tasks-and-sprints/tasks.md`](../11-archive/tasks.md)
- [`05-tasks-and-sprints/refactor-tasks.md`](../11-archive/refactor-tasks.md)
