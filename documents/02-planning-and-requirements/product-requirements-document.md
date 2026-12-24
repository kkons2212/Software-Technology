# Product Requirements Document (PRD)

> **Phase:** 2. Planning & Requirements  
> **Owner:** Product Manager / Product Owner  
> **Audience:** Engineering, Design (UI/UX), QA, Business Stakeholders  
> **When to Use:** Before design and development to define user problems, target personas, functional requirements, non-goals, and acceptance criteria.

---

## 1. Summary & Context

| Field | Value |
| :--- | :--- |
| **Feature / Product** | Cu Chi Tunnels Smart Multilingual Audio Guide & Interactive Map System |
| **Author (PM)** | `[Name]` |
| **Status** | `[Draft \| In Review \| Approved]` |
| **Target Release** | `[vX.Y / YYYY-MM-DD]` |

- **Problem Statement:** Visitors exploring the outdoor Cu Chi Tunnels Historical Relic Site lack an intuitive, zero-install, multilingual audio guide that automatically narrates exhibits based on physical proximity, while museum administrators lack a unified portal to manage exhibits, GPS geofences, AI-assisted translations, neural audio assets, and visitor telemetry.
- **Proposed Solution:** A two-client web platform (`VisitorApp` mobile PWA + `AdminPortal` desktop web app) backed by a FastAPI 3-tier API, Aiven MySQL 8.0 database, Supabase Storage CDN, OPUS-MT/OpenRouter translation, Edge-TTS synthesis, OpenStreetMap/OSRM routing, and PayOS (VietQR)/PayPal payment webhooks.

---

## 2. Goals, Non-Goals & Success Metrics

### 2.1 Goals
- Provide zero-install mobile web access with live GPS tracking, interactive map markers, teaser previews, and hands-free geofence-triggered narration (`UC-01`).
- Protect full exhibit narratives and MP3 audio behind a 24-hour paid Visiting Session with Session Code recovery (`UC-06`).
- Automate Vietnamese-to-multilingual (`en`, `ja`, `ko`, `zh`) AI translation and Edge-TTS audio synthesis with mandatory admin review before publishing (`UC-03`, `UC-04`).
- Deliver real-time visitor density heatmaps, dwell-time analytics, storage capacity alerts (`>85%`), and CSV/JSON exports (`UC-05`).

### 2.2 Non-Goals (Out of Scope)
- Native iOS/Android mobile applications (PWA/mobile browser only).
- Removed legacy Use Cases (`10-archive/UC-07(removed).md`, `10-archive/UC-08(removed).md`).

### 2.3 Success Metrics (KPIs)
| Metric | Current Baseline | Target | Measurement Source |
| :--- | :--- | :--- | :--- |
| Unit test coverage (Backend) | `[Baseline not recorded]` | `>= 80%` | `pytest --cov=app` (`tasks.md`) |
| Audio cache storage alert threshold | `0%` | Alert at `> 85%` | System Health monitoring (`UC-05`) |

---

## 3. Target Users & User Stories

- **Primary Persona:** **Museum Visitor** — explores the outdoor Cu Chi Tunnels site using a mobile browser; needs language selection, free previews, quick VietQR/card checkout, 24h session recovery, GPS-triggered audio, and walking directions.
- **Secondary Persona:** **Museum Administrator / Curator** — manages exhibits, GPS geofences, multilingual translation review, audio regeneration, and visitor/system telemetry on desktop.

### Key User Stories (23 Stories across 6 Use Cases — 102 SP)
| Story ID | User Story | Use Case | Priority |
| :--- | :--- | :---: | :---: |
| `US 01.1` | Interactive Outdoor Map, Header & Real-Time GPS Tracking | `UC-01` | `Must Have` |
| `US 01.2` | Tap Map Marker for Teaser Preview Bottom Sheet | `UC-01` | `Must Have` |
| `US 01.3` | Automated Voice Narration on GPS Proximity & Mini Audio Player | `UC-01` | `Must Have` |
| `US 01.4` | Intelligent Recommended Walking Route Wayfinding | `UC-01` | `Should Have` |
| `US 02.1` | Administrator Authentication & Portal Login | `UC-02` | `Must Have` |
| `US 02.2` | Brute-Force Protection & Account Lockout | `UC-02` | `Must Have` |
| `US 02.3` | Secure Session Management & Inactivity Logout | `UC-02` | `Should Have` |
| `US 03.1` | Create Digitized Exhibit Profile & Cover Image Upload | `UC-03` | `Must Have` |
| `US 03.2` | Interactive GPS Geolocation & Geofence Calibration | `UC-03` | `Must Have` |
| `US 03.3` | Deactivate / Hide Exhibit & Invalidate Navigation Route | `UC-03` | `Should Have` |
| `US 03.4` | Update Exhibit Details & Synchronize Translation Status | `UC-03` | `Must Have` |
| `US 04.1` | Multilingual Translation Audit & Historical Terminology Refinement | `UC-04` | `Must Have` |
| `US 04.2` | Audio Guide Preview & Dynamic Voice Re-generation | `UC-04` | `Must Have` |
| `US 04.3` | Administrative Approval & Live Mobile App Synchronization | `UC-04` | `Must Have` |
| `US 04.4` | Automated AI Translation & Audio Synthesis Pipeline | `UC-04` | `Must Have` |
| `US 05.1` | Real-Time Visitor Density Heatmap | `UC-05` | `Should Have` |
| `US 05.2` | Exhibit Rankings, Dwell Times & Language Demographics | `UC-05` | `Must Have` |
| `US 05.3` | Static Audio Storage Capacity Alert & Orphan Pruning | `UC-05` | `Must Have` |
| `US 05.4` | Telemetry Filtering & Structured Data Export | `UC-05` | `Should Have` |
| `US 06.1` | Frictionless Digital Admission Checkout via VietQR & Cards | `UC-06` | `Must Have` |
| `US 06.2` | Webhook-Driven 24-Hour Visiting Session Activation | `UC-06` | `Must Have` |
| `US 06.3` | Multi-Device Session Recovery via Session Code | `UC-06` | `Should Have` |
| `US 06.4` | Content Protection & Narrative/Audio Decryption Access Control | `UC-06` | `Must Have` |

*(Full acceptance criteria for all 23 stories are maintained in [`01-requirements/PRD.md`](../11-archive/PRD.md) and [`05-tasks-and-sprints/tasks.md`](../11-archive/tasks.md).)*

---

## 4. Functional Requirements & Acceptance Criteria

| Req ID | Requirement | Acceptance Criteria | Priority |
| :--- | :--- | :--- | :---: |
| `FR-01` | Interactive outdoor map, GPS tracking, and walking route (`UC-01`) | Fullscreen Leaflet map on 360–430px viewports; fallback to Main Entrance (`11.1432, 106.4631`) on GPS denial; `PUBLISHED`-only language filter; OSRM + Dijkstra trail fallback | `Must` |
| `FR-02` | Multi-admin auth & lockout (`UC-02`) | Bcrypt ($\ge 12$) / Argon2id password hashing; 15-min lockout after 5 consecutive failed attempts; HttpOnly `SameSite=Strict` JWT cookie | `Must` |
| `FR-03` | POI catalog, image upload & geofence calibration (`UC-03`) | Coordinates validated within Cu Chi site bounding box; `< 5MB` JPEG/PNG/WebP upload to Supabase Storage; deactivating POI hides it from visitor map/routes | `Must` |
| `FR-04` | Automated AI translation, Edge-TTS & admin publishing (`UC-04`) | Async translation (`en`, `ja`, `ko`, `zh`) with up to 3 retries; SHA-256 text-hash audio cache reuse; text edits mark audio "Needs Update"; only "Approved & Published" syncs to visitors | `Must` |
| `FR-05` | Visitor telemetry, storage alerts & export (`UC-05`) | Density heatmap, exhibit rankings, dwell times, language stats; `>85%` storage warning & orphan cleanup; CSV/JSON export | `Must` |
| `FR-06` | Digital admission payment & 24h session gating (`UC-06`) | Paywall locks full text & audio; PayOS/VietQR & PayPal webhook activates 24h session + Session Code for device recovery | `Must` |

---

## 5. Non-Functional Requirements

- **Performance & Latency:** Backend API on Render Singapore (`ap-southeast-1`) with Aiven MySQL & Supabase CDN in Singapore; HTTP 307 redirect for direct CDN MP3 streaming; 600s keep-alive ping to primary translation service.
- **Security & Privacy:** Bcrypt ($\ge 12$) / Argon2id, 5-attempt 15-min lockout, HttpOnly `SameSite=Strict` JWT cookies, signed payment webhooks, Gitleaks secret scanning in CI.
- **Reliability & Accessibility:** Web Speech API client fallback when MP3 synthesis/streaming is unavailable; mobile-first 44x44px touch targets; zero-reload i18n language switching.

*(See [`non-functional-requirements.md`](../03-design-and-architecture/non-functional-requirements.md) for detailed rules.)*

---

## 6. Dependencies & Open Questions

### 6.1 Dependencies
- Vercel (Frontend SPA), Render.com (FastAPI Backend), Aiven Cloud (MySQL 8.0), Supabase Storage (`museum-media`), Auto_Translate (OPUS-MT) + OpenRouter, Microsoft Edge-TTS, PayOS/VietQR & PayPal, OpenStreetMap & OSRM.

---

## 7. Recommended Diagrams `[Optional]`
> **Use when:** Aligning Product, Design, and Engineering on actors, workflows, UI journeys, or entity lifecycles.

- **Use Case Diagram:** [`use-case-diagram.md`](../09-diagrams/use-case-diagram.md)
- **Activity Diagram:** [`activity-diagram.md`](../09-diagrams/activity-diagram.md)
- **Sequence Diagram:** [`sequence-diagram.md`](../09-diagrams/sequence-diagram.md)
- **ERD Diagram:** [`erd-diagram.md`](../09-diagrams/erd-diagram.md)

---

## Quality Checklist
- [x] Problem statement is validated by user research, data, or stakeholder need.
- [x] Both **Goals** and **Non-Goals** are crystal clear.
- [x] Every `P0` / `Must Have` requirement has testable acceptance criteria.
- [x] Dependencies are identified.

## References
- [`01-requirements/PRD.md`](../11-archive/PRD.md)
- [`01-requirements/use-cases/`](../11-archive/use-cases/)
- [`02-architecture-and-mapping/System-Architecture.md`](../11-archive/System-Architecture.md)
