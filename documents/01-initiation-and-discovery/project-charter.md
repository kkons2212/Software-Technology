# Project Charter

> **Phase:** 1. Initiation & Discovery  
> **Owner:** Project Sponsor / Project Manager  
> **Audience:** Executive Sponsors, Core Delivery Team, Key Stakeholders  
> **When to Use:** Before kickoff to formally authorize the project, align on scope boundaries, and establish governance.

---

## 1. Document Control & Overview

| Field | Value |
| :--- | :--- |
| **Project Name** | Cu Chi Tunnels Smart Multilingual Audio Guide & Interactive Map System (`smart-museum`) |
| **Project ID / Code** | `[PRJ-001]` |
| **Project Sponsor** | `[Name, Title]` |
| **Project Manager / Lead** | `[Name, Title]` |
| **Status** | `[Draft \| In Review \| Approved]` |
| **Version** | `[1.0]` |
| **Date** | `[YYYY-MM-DD]` |

---

## 2. Purpose & Business Objectives

- **Problem Statement / Background:** Static physical artifacts, outdoor heritage grounds, underground tunnel complexes, and scholarly historical documentation at the Cu Chi Tunnels Historical Relic Site lack an automated, interactive, multilingual digital tour experience. Visitors need zero-install mobile access, automated GPS proximity audio narration, and walking wayfinding, while museum staff need centralized exhibit, translation, and telemetry management.
- **Project Vision:** Transform the Cu Chi Tunnels Historical Site into a vibrant, intuitive, multilingual digital tour experience through frictionless online admission payments (24-hour visiting sessions), automated GPS geofence-triggered neural voice narrations, recommended walking routes, and real-time operational telemetry.
- **Measurable Objectives:**
  - Deliver 6 core Use Cases (`UC-01`–`UC-06`) across 23 User Stories (102 Story Points, 92 engineering tasks) and 31 SISE refactoring tasks.
  - Achieve $\ge 80\%$ automated unit test coverage on backend modules (`pytest`) and enforce SISE complexity limits ($M \le 6, K \le 2$).
  - Operate on a zero-cost cloud deployment tier (Vercel, Render, Aiven MySQL, Supabase Storage) with automated CI/CD gates.

---

## 3. Success Criteria & KPIs

| Metric / KPI | Baseline | Target | Measurement Method |
| :--- | :--- | :--- | :--- |
| Backend unit test coverage | `[Baseline not recorded]` | `>= 80%` | `pytest --cov=app --cov-fail-under=80` in CI |
| Code complexity & exit points (SISE) | `[Baseline not recorded]` | `M <= 6, K <= 2` | `check_sise_rules.py` & `check_architecture.py` |
| Audio cache storage alert threshold | `0%` | Alert at `> 85%` capacity | System Health monitoring (`UC-05`) |

---

## 4. Scope & Major Deliverables

### 4.1 In-Scope
- **Visitor Mobile PWA (`VisitorApp`):** Interactive Leaflet/OpenStreetMap map with real-time GPS tracking, dynamic published language switcher, POI teaser bottom sheets, VietQR (PayOS) / PayPal admission checkout, 24-hour Visiting Session & Session Code recovery, GPS geofence-triggered MP3 narration (with Web Speech API fallback), and hybrid OSRM + internal trail Dijkstra walking wayfinding (`UC-01`, `UC-06`).
- **Multi-Admin Portal (`AdminPortal`):** Multi-admin authentication with Bcrypt/Argon2id, 5-attempt 15-minute lockout, HttpOnly JWT sessions, POI & geofence management with bounding-box validation and cover image upload, automated AI translation (OPUS-MT / OpenRouter) & Edge-TTS synthesis pipeline, linguistic review & publishing workflow, visitor density heatmaps, telemetry export (CSV/JSON), and orphan media pruning (`UC-02`, `UC-03`, `UC-04`, `UC-05`).

### 4.2 Out-of-Scope
- Removed legacy Use Cases archived in [`10-archive/UC-07(removed).md`](../11-archive/UC-07(removed).md) and [`10-archive/UC-08(removed).md`](../11-archive/UC-08(removed).md).
- Native iOS/Android app store binaries (system is delivered as a zero-install responsive web application / PWA).

### 4.3 Major Deliverables
| Deliverable | Description | Target Milestone |
| :--- | :--- | :--- |
| **Requirements & Architecture Docs** | PRD, 6 Use Case specs (`UC-01`–`UC-06`), System Architecture, 8-table MySQL ERD, API docs, DFD | `[Milestone / Date]` |
| **Backend API (`MVP/backend`)** | FastAPI 3-tier backend (Controllers, Services, Repositories, Integrations) + MySQL 8.0 DDL & seed scripts | `[Milestone / Date]` |
| **Frontend Web App (`MVP/frontend`)** | React 18 + Vite + Tailwind CSS + Leaflet mobile visitor PWA and desktop admin portal | `[Milestone / Date]` |
| **CI/CD & Cloud Deployment** | GitHub Actions CI/CD gates + Vercel, Render, Aiven MySQL, and Supabase Storage deployment | `[Milestone / Date]` |

---

## 5. High-Level Timeline & Milestones

| Milestone | Description | Target Date | Owner |
| :--- | :--- | :--- | :--- |
| **Kickoff & Charter Approval** | Formal authorization and team alignment | `[YYYY-MM-DD]` | `[Sponsor / PM]` |
| **Planning & Architecture Complete** | Requirements and technical design signed off | `[YYYY-MM-DD]` | `[PM / Tech Lead]` |
| **MVP / Beta Release** | Core functionality available for validation | `[YYYY-MM-DD]` | `[Delivery Lead]` |
| **Go-Live / Closure** | Production launch and formal handover | `[YYYY-MM-DD]` | `[PM]` |

---

## 6. Key Stakeholders & Roles

| Name / Group | Role | Responsibility |
| :--- | :--- | :--- |
| `[Name]` | **Executive Sponsor** | Funding approval, strategic direction, escalation point |
| `[Name]` | **Project Manager** | Day-to-day execution, schedule, risk, and stakeholder alignment |
| `[Name]` | **Technical Lead** | Architecture, engineering standards, technical delivery |
| `[Name]` | **Product / Business Owner** | Requirements prioritization and acceptance |
| **Museum Visitors** | **End-User Actor** | Explore Cu Chi Tunnels via mobile browser, unlock 24h tour, listen to GPS-triggered narrations |
| **Museum Curators / Administrators** | **Administrative Actor** | Manage POI catalog, GPS geofences, multilingual translations, audio guides, and facility telemetry |

---

## 7. High-Level Risks & Constraints `[Optional]`

| Risk / Constraint | Impact | Mitigation |
| :--- | :---: | :--- |
| **Free-tier cold starts & AI translation timeouts** | `M` | Periodic 600s `/health` keep-alive ping to primary Render OPUS-MT API + automatic fallback to OpenRouter (`openrouter/free`) |
| **Weak outdoor cellular connectivity at relic site** | `H` | Audio caching via Supabase CDN + client-side Web Speech API fallback when audio synthesis/streaming fails |
| **Strict zero-cost cloud hosting constraint** | `M` | Architecture distributed across Vercel Hobby, Render Free, Aiven Free MySQL, and Supabase Free (1GB storage with `>85%` capacity alert & orphan pruning) |

## 8. Approval & Sign-Off `[Optional]`

| Role | Name | Signature / Approval | Date |
| :--- | :--- | :--- | :--- |
| **Project Sponsor** | `[Name]` | `[Pending / Approved]` | `[YYYY-MM-DD]` |
| **Project Manager** | `[Name]` | `[Pending / Approved]` | `[YYYY-MM-DD]` |

---

## Quality Checklist
- [x] Purpose, vision, and measurable objectives are clear and specific.
- [x] In-scope and out-of-scope boundaries are explicitly stated.
- [ ] Timeline milestones, roles, and sign-offs are agreed by stakeholders.
- [x] Key risks and constraints are identified with mitigations.

## References
- [`01-requirements/PRD.md`](../11-archive/PRD.md)
- [`02-architecture-and-mapping/System-Architecture.md`](../11-archive/System-Architecture.md)
- [`05-tasks-and-sprints/tasks.md`](../11-archive/tasks.md)
