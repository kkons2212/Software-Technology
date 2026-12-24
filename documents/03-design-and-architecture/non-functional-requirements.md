# Non-Functional Requirements (NFR) Specification

> **Phase:** 3. Design & Architecture  
> **Owner:** System Architect / Tech Lead  
> **Audience:** Engineering, QA, SRE/Operations, Product  
> **When to Use:** During planning/design to quantify measurable quality attributes (performance, availability, scalability, security) before building.

---

## 1. Overview

| Field | Value |
| :--- | :--- |
| **System / Project** | Cu Chi Tunnels Smart Multilingual Audio Guide & Interactive Map System |
| **Owner** | `[Architect / Tech Lead]` |
| **Status** | `[Draft \| Approved]` |

---

## 2. Performance & Architecture Targets

| Requirement ID | Metric | Target | Conditions / Pattern | Verification Method |
| :--- | :--- | :--- | :--- | :--- |
| `NFR-PERF-01` | Audio streaming offload | Direct CDN delivery via `HTTP 307` redirect | Visitor MP3 playback (`GET /api/v1/audio/{poi_id}`) | Backend unit tests & Supabase CDN |
| `NFR-PERF-02` | Weak-network audio fallback timeout | `<= 3.5 s` stream hang threshold | Switch to browser `Web Speech API` under weak 3G/4G | Frontend playback fallback logic (`ux-rules.md`) |
| `NFR-PERF-03` | Primary translation keep-alive | `600 s` periodic `/health` ping | Prevent Render OPUS-MT cold-start timeouts (`70.0 s` request timeout) | Background worker & env config |
| `NFR-PERF-04` | GPS geofence anti-spam cooldown | `600 s` (10 min) per POI | Suppress duplicate auto-triggers within same POI radius | `useGeofenceTrigger` unit tests |

---

## 3. Reliability, Fallbacks & Storage Capacity

| Requirement ID | Metric | Target | Notes |
| :--- | :--- | :--- | :--- |
| `NFR-REL-01` | Translation provider resilience | Up to `3` exponential-backoff retries + OpenRouter fallback | `TRANSLATION_PROVIDERS_ORDER=render_api,openrouter` |
| `NFR-REL-02` | Wayfinding resilience | OSRM primary + 38-node Bến Dược Dijkstra trail fallback | Automatic fallback in `wayfinding_service.py` |
| `NFR-REL-03` | Audio storage capacity alerting | Warning at `>= 85%`, Critical at `>= 95%` | Admin sticky banner + `POST /api/v1/admin/storage/clean-orphans` |

---

## 4. Security, Maintainability & Accessibility

- **Security (`PRD.md`, `dev-rules.md`, `ci.yml`):**
  - Admin passwords hashed with Bcrypt (cost factor `>= 12`) or Argon2id.
  - Anti-brute-force lockout: `15-minute` account lock (`HTTP 423`) after `5` consecutive failed login attempts; all attempts logged in `Audit`.
  - Admin sessions use `HttpOnly`, `SameSite=Strict` JWT cookies (`30-minute` idle timeout, `60-minute` max lifetime per `PRD.md` / `ux-rules.md`).
  - TLS encrypted MySQL connection (`Aiven Cloud`), signed payment webhooks (`PAYOS_CHECKSUM_KEY`), and automated Gitleaks secret scanning in CI.
- **Maintainability (`refactor-rules.md`, `tasks.md`, `ci.yml`):**
  - Strict 3-tier architecture (`check_architecture.py`), SISE gates (`M <= 6`, `K <= 2`, nesting `<= 3`, `check_sise_rules.py`), Ruff + Black formatting, and `>= 80%` backend unit test coverage (`pytest --cov-fail-under=80`).
- **Accessibility & Outdoor Usability (`ui-rules.md`):**
  - Outdoor text contrast `>= 7:1` (WCAG AAA `#0F172A` on `#FFFFFF`), minimum `16px` mobile narration text, `44px x 44px` touch targets with `>= 8px` padding.
  - Multi-script font stack (`Inter`, `system-ui`, `-apple-system`, `Noto Sans`) for Vietnamese, English, Japanese, Korean, Chinese, and French.

---

## Quality Checklist
- [x] Documented performance, fallback, security, maintainability, and accessibility rules are quantified.
- [x] Verification methods match automated CI gates and unit test targets.
- [ ] Formal uptime SLA / RPO / RTO targets defined by operations if required.

## References
- [`01-requirements/PRD.md`](../11-archive/PRD.md)
- [`03-guidelines/dev-rules.md`](../11-archive/dev-rules.md)
- [`03-guidelines/refactor-rules.md`](../11-archive/refactor-rules.md)
- [`03-guidelines/ui-rules.md`](../11-archive/ui-rules.md)
- [`03-guidelines/ux-rules.md`](../11-archive/ux-rules.md)
