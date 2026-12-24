# Low-Level Design (LLD) / Technical Design Document (TDD)

> **Phase:** 3. Design & Architecture  
> **Owner:** Senior Engineer / Feature Lead  
> **Audience:** Implementation Engineers, Reviewers, QA  
> **When to Use:** Before coding complex features, services, or data pipelines to align on module structure, interfaces, error handling, and test strategy.

---

## 1. Document Overview

| Field | Value |
| :--- | :--- |
| **Feature / Module** | Cu Chi Tunnels Smart Audio Guide — Fullstack 3-Tier Application (`MVP/backend` & `MVP/frontend`) |
| **Author** | `[Engineer Name]` |
| **Related PRD / HLD** | [`System-Architecture.md`](../11-archive/System-Architecture.md), [`PRD.md`](../11-archive/PRD.md) |
| **Status** | `[Draft \| In Review \| Approved]` |

- **Purpose:** Define the module boundaries, 3-tier layering rules, SISE control-flow standards ($M \le 6, K \le 2$), error-handling patterns, and integration contracts across the FastAPI backend and React/Leaflet frontend.

---

## 2. Module & Component Design

### 2.1 Backend 3-Tier Architecture (`MVP/backend/app/`)
Enforced statically by `MVP/backend/scripts/check_architecture.py`:
- **Layer 1 — API Routing Controllers (`app/controllers/`):** HTTP request parsing, dependency injection, status codes, and response serialization (`admin_poi_controller.py`, `analytics_controller.py`, `audio_controller.py`, `auth_controller.py`, `geofence_controller.py`, `language_controller.py`, `media_controller.py`, `payment_controller.py`, `poi_controller.py`, `session_controller.py`, `system_controller.py`, `system_health_controller.py`, `telemetry_controller.py`, `tour_controller.py`, `translation_controller.py`).
- **Layer 2 — Business Logic Services (`app/services/`):** Domain rules, validation, coordinate bounding-box checks, SHA-256 audio caching, hybrid OSRM + Dijkstra wayfinding, payment/session activation, and background translation/TTS orchestration.
- **Layer 3 — Data Access Repositories (`app/repositories/`) & Integrations (`app/integrations/`):**
  - SQLAlchemy 2.0 ORM persistence using **Just-In-Time (JIT) DB connections** (open-query-close immediately, no long-lived DB sessions across external HTTP calls).
  - External adapters: `StorageClient` (Supabase `museum-media`), `EdgeTTSClient`, `DeepTranslatorClient` (Render OPUS-MT + OpenRouter fallback), and `PaypalClient`.

### 2.2 Frontend 3-Tier Architecture (`MVP/frontend/src/`)
Enforced statically by `MVP/frontend/scripts/check_frontend_rules.js`:
- **API / Service Layer (`src/api/`, `src/services/`):** REST calls to `VITE_API_BASE_URL` (proxied via `vercel.json` `/api` rewrites in production).
- **Hooks & State Layer (`src/hooks/`, `src/context/`, `src/contexts/`):** `useGeolocation` (`watchPosition` with `clearWatch` cleanup), geofence trigger engine with 10-minute (600s) cooldown, audio player singleton, and zero-reload i18n state.
- **Views & Components (`src/views/`, `src/components/`):** `VisitorApp` (mobile-first Leaflet map, bottom sheet, mini audio player, checkout/restore modal) and `AdminPortal` (POI catalog, translation audit, analytics heatmap, system health).

---

## 3. Interfaces, Data Structures & Contracts

### 3.1 SISE (Single Intent Structured Exit) Function Anatomy
Per [`refactor-rules.md`](../11-archive/refactor-rules.md), Layer 2 Services and Layer 3 Repositories follow a 3-phase structure:
1. **Phase 1 — Top-of-Scope Gate:** Validate inputs/preconditions (`K <= 2` exit points total).
2. **Phase 2 — Linear Compute:** Execute business logic into explicit accumulator variables (`resolved_result`, `response_dto`), with Cyclomatic Complexity $M \le 6$, nesting depth $\le 3$, and ternary depth $\le 1$.
3. **Phase 3 — Unified Exit:** Single terminal `return` statement (explicit `bool(...)` coercion where applicable).

### 3.2 Core Runtime Flows
1. **Audio Streaming (`GET /api/v1/audio/{poi_id}`):** Verify 24h `VisitorSession` paywall → return **HTTP 307 Temporary Redirect** directly to Supabase CDN MP3 URL.
2. **POI Creation & Async AI Pipeline:** Commit POI (`PENDING`) to Aiven MySQL → spawn `BackgroundTask` → translate (`vi` → `en`, `ja`, `ko`, `zh`) with up to 3 retries → compute SHA-256 text hash → reuse cached MP3 or synthesize via Edge-TTS → upload to Supabase `museum-media/audio/` → update status to `READY`.
3. **Wayfinding (`tour_controller.py` -> `wayfinding_service.py`):** Query OSRM foot routing; on failure, fall back to internal Dijkstra shortest path over 38 Bến Dược trail nodes and return RFC 7946 `GeoJsonRouteFeature`.

---

## 4. Error Handling & Edge Cases

| Failure Scenario | Detection | Handling / Recovery |
| :--- | :--- | :--- |
| **Primary Render OPUS-MT timeout / error** | HTTP timeout / non-2xx | Retry with exponential backoff (up to 3 attempts), then fall back to OpenRouter (`openrouter/free`). |
| **Edge-TTS / CDN stream stall (> 3.5s) on mobile** | Stream load timeout | Abort stream and fall back to browser `Web Speech API` (`window.speechSynthesis`) using cached text & BCP-47 code (`# FALLBACK-LOGIC`). |
| **POI coordinates outside Cu Chi bounds** | Bounding-box validation | Reject with HTTP 400/422; highlight inputs red and disable save in Admin UI. |
| **Admin brute-force login (>= 5 failed attempts)** | `FalsedAttempts >= 5` | Lock account for 15 minutes (`Lockeduntil`), log to `Audit`, return `HTTP 423 Locked`. |
| **Translation text edited by Admin** | Content change on `POITranslation` | Set status to `NEEDS_UPDATE` and disable `"Approve & Publish"` until audio is regenerated. |

---

## 5. Testing Strategy

- **Unit Tests:** 1-to-1 unit test files per backend module (`MVP/backend/tests/unit/`, `pytest --cov=app --cov-fail-under=80`) and frontend module (`Vitest` in `MVP/frontend/src/`).
- **Static & Architecture Gates:** `python scripts/check_architecture.py`, `python scripts/check_sise_rules.py`, `ruff check .`, `black --check .`, `node scripts/check_frontend_rules.js`, and MySQL 8.0 DDL verification (`scripts/mysql_schema.sql`) in CI.

---

## 6. Recommended Diagrams `[Optional]`

- **Sequence Diagram:** [`sequence-diagram.md`](../09-diagrams/sequence-diagram.md)
- **Activity Diagram:** [`activity-diagram.md`](../09-diagrams/activity-diagram.md)

---

## Quality Checklist
- [x] Module boundaries, interfaces, and data structures are unambiguous.
- [x] Error handling, retries, and edge cases are explicitly addressed.
- [x] Unit and static verification expectations are defined.
- [ ] Design sign-off recorded by reviewers.

## References
- [`02-architecture-and-mapping/Code-mapping.md`](../08-architecture-and-mapping/Code-mapping.md)
- [`03-guidelines/dev-rules.md`](../11-archive/dev-rules.md)
- [`03-guidelines/refactor-rules.md`](../11-archive/refactor-rules.md)
