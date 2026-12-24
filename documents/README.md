# CU CHI TUNNELS SMART AUDIO GUIDE SYSTEM — DOCUMENTATION
## Smart Multilingual Audio Guide & Interactive Map System

Welcome to the central technical documentation hub for the **Smart Multilingual Audio Guide & Exhibit Management System**.  
Documents are organized into standardized lifecycle phases alongside active technical reference guides and archived legacy files.

---

## 📂 DIRECTORY STRUCTURE

### 1. [01-initiation-and-discovery/](./01-initiation-and-discovery/)
* [`project-charter.md`](./01-initiation-and-discovery/project-charter.md): Project vision, objectives, scope boundaries, deliverables, and key stakeholders.

### 2. [02-planning-and-requirements/](./02-planning-and-requirements/)
* [`project-management-plan.md`](./02-planning-and-requirements/project-management-plan.md): Delivery methodology, quality gates, and configuration management.
* [`business-requirements-document.md`](./02-planning-and-requirements/business-requirements-document.md): Business context, B1–B5 workflows, and business requirements (`BR-01`–`BR-06`).
* [`product-requirements-document.md`](./02-planning-and-requirements/product-requirements-document.md): Personas, 23 User Stories across `UC-01`–`UC-06`, and functional acceptance criteria.
* [`work-breakdown-structure-and-schedule.md`](./02-planning-and-requirements/work-breakdown-structure-and-schedule.md): WBS across 6 feature Epics (92 tasks / 102 SP) and 7 SISE refactoring Epics (31 tasks / 47 SP).
* [`procurement-and-vendor-management-plan.md`](./02-planning-and-requirements/procurement-and-vendor-management-plan.md): Third-party cloud/API inventory and documented fallback/exit strategies.

### 3. [03-design-and-architecture/](./03-design-and-architecture/)
* [`low-level-design.md`](./03-design-and-architecture/low-level-design.md): 3-tier backend/frontend architecture, SISE anatomy ($M \le 6, K \le 2$), and error-handling patterns.
* [`api-specification.md`](./03-design-and-architecture/api-specification.md): REST API endpoints, auth gates, Auto_Translate contract, and status codes.
* [`database-schema-and-erd.md`](./03-design-and-architecture/database-schema-and-erd.md): 8-table MySQL 8.0+ InnoDB schema summary, indexes, constraints, and ERD.
* [`ui-ux-wireframes-and-design-system.md`](./03-design-and-architecture/ui-ux-wireframes-and-design-system.md): Outdoor mobile-first PWA & desktop admin design tokens, components, and UX rules.
* [`non-functional-requirements.md`](./03-design-and-architecture/non-functional-requirements.md): Performance, fallback resilience, security invariants, maintainability, and accessibility targets.

### 4. [04-execution-and-development/](./04-execution-and-development/)
* [`developer-onboarding-and-setup-guide.md`](./04-execution-and-development/developer-onboarding-and-setup-guide.md): Local Docker MySQL, FastAPI backend, and Vite frontend setup & commands.
* [`code-review-and-pr-templates.md`](./04-execution-and-development/code-review-and-pr-templates.md): PR checklist aligned with CI gates, 3-tier layering, SISE rules, and 1-to-1 unit tests.

### 5. [05-testing-verification-and-release/](./05-testing-verification-and-release/)
* [`test-plan-and-strategy.md`](./05-testing-verification-and-release/test-plan-and-strategy.md): Unit, schema, and static analysis strategy (`pytest >= 80%`, Vitest, CI quality gates).

### 6. [06-operations-monitoring-and-maintenance/](./06-operations-monitoring-and-maintenance/)
* [`user-manual-and-knowledge-base.md`](./06-operations-monitoring-and-maintenance/user-manual-and-knowledge-base.md): Visitor & Admin quick-start guides, workflows, and troubleshooting FAQ.

### 7. [09-diagrams/](./09-diagrams/)
* [`use-case-diagram.md`](./09-diagrams/use-case-diagram.md): Use Case diagrams for `UC-01`–`UC-06`.
* [`activity-diagram.md`](./09-diagrams/activity-diagram.md): Activity diagrams for `UC-01`–`UC-06`.
* [`sequence-diagram.md`](./09-diagrams/sequence-diagram.md): End-to-end Visitor journey sequence diagram.
* [`erd-diagram.md`](./09-diagrams/erd-diagram.md): MySQL 8.0+ 8-table Entity-Relationship Diagram.

---

## 🛠️ ACTIVE TECHNICAL REFERENCE FOLDERS (NON-MIGRATED)

* **[07-requirements/](./07-requirements/):** [`UC-FRAME.md`](./07-requirements/UC-FRAME.md) (Use Case specification template).
* **[08-architecture-and-mapping/](./08-architecture-and-mapping/):**
  * [`DFD.md`](./08-architecture-and-mapping/DFD.md): Data Flow Diagrams (Level 0, Level 1, Level 2).
  * [`Code-mapping.md`](./08-architecture-and-mapping/Code-mapping.md) / [`Code-mapping-vi.md`](./08-architecture-and-mapping/Code-mapping-vi.md) / [`Code-mapping(for-agent).md`](./08-architecture-and-mapping/Code-mapping(for-agent).md): Source code navigation maps.
  * [`assets/component_diagram.jpg`](./08-architecture-and-mapping/assets/component_diagram.jpg): High-level component diagram image.
* **[10-infrastructure-and-setup/](./10-infrastructure-and-setup/):**
  * [`Database-Setup.md`](./10-infrastructure-and-setup/Database-Setup.md), [`Payment-Setup.md`](./10-infrastructure-and-setup/Payment-Setup.md), [`Translation-Setup.md`](./10-infrastructure-and-setup/Translation-Setup.md), [`Deployment-Plan.md`](./10-infrastructure-and-setup/Deployment-Plan.md).

---

## 📦 [11-archive/](./11-archive/) — Archived & Superseded Documents
Contains migrated source documents (`PRD.md`, `use-cases/UC-01`–`UC-06`, `System-Architecture.md`, `API-Documentation.md`, `Visitor-Sequence-Diagram.md`, `Database-Schema-ERD.md`, `dev-rules.md`, `refactor-rules.md`, `ui-rules.md`, `ux-rules.md`, `tasks.md`, `refactor-tasks.md`), removed Use Cases (`UC-07(removed).md`, `UC-08(removed).md`), and legacy `DEPRECATED_*.md` files.
