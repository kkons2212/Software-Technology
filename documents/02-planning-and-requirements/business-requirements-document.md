# Business Requirements Document (BRD)

> **Phase:** 2. Planning & Requirements  
> **Owner:** Business Analyst / Product Owner  
> **Audience:** Executive Sponsors, Product, Engineering, Compliance  
> **When to Use:** Before writing detailed product/technical specs to capture *what* the business needs and *why* (without prescribing implementation).

---

## 1. Document Control & Executive Summary

| Field | Value |
| :--- | :--- |
| **Project / Initiative** | Cu Chi Tunnels Smart Multilingual Audio Guide & Interactive Map System |
| **Author(s)** | `[Name, Role]` |
| **Version / Status** | `[1.0 — Draft \| In Review \| Approved]` |
| **Date** | `[YYYY-MM-DD]` |

- **Executive Summary:** The Smart Museum System transforms static physical artifacts, heritage grounds, underground tunnel complexes, and scholarly historical documentation of the Cu Chi Tunnels Historical Site into an interactive, multilingual digital tour experience. Designed around two human actors—**Museum Visitors** and **Museum Administrators**—the platform commercializes digital audio tours via online admission payments (24-hour visiting sessions), automates multilingual AI translation and neural voice synthesis, triggers GPS proximity audio narrations, guides visitors along recommended walking routes, and provides real-time operational telemetry and storage health monitoring.

---

## 2. Current State vs. Future State

- **Current State & Pain Points:** Static physical artifacts, outdoor relic grounds, and scholarly historical documentation lack automated multilingual audio guidance, interactive GPS navigation, and centralized digital telemetry/content management.
- **Desired Future State:** Visitors access a zero-install mobile web application, pay a fixed digital admission fee via VietQR or international card to unlock a 24-hour Visiting Session, and receive hands-free GPS geofence-triggered voice narrations in their preferred language with recommended walking routes. Multiple Administrators collaboratively manage exhibits, GPS geofences, AI-assisted translations, audio regeneration, and real-time visitor density and storage health dashboards.

---

## 3. Business Objectives & Success Criteria

| Objective ID | Business Objective | Success Metric / KPI | Target |
| :--- | :--- | :--- | :--- |
| `BO-01` | Commercialize digital audio tours with content protection | 24-hour session activation & paywall enforcement | Webhook-verified payment unlocks full narrative & audio for 24h |
| `BO-02` | Deliver hands-free multilingual outdoor tour experience | Automated GPS proximity narration & walking wayfinding | Auto-trigger within configured geofence radius (default 30m) |
| `BO-03` | Automate multilingual content & audio production | AI translation & neural TTS pipeline with text-hash caching | Automatic translation (`en`, `ja`, `ko`, `zh`) + audio cache hit reuse |
| `BO-04` | Ensure historical/cultural accuracy before public release | Mandatory administrative review & publishing gate | Only `Approved & Published` translations/audio sync to visitors |
| `BO-05` | Maintain operational visibility & storage health | Real-time telemetry & storage threshold alerting | Automated warning when audio cache storage exceeds `85%` |

---

## 4. Scope Boundaries

### 4.1 In-Scope
- **B1 – Platform Setup, Administrative Governance & Admission Pricing:** Fixed admission pricing, site boundaries, target language suites, and multi-admin credential & session governance.
- **B2 – Exhibit Cataloging, GPS Geofencing & Automated AI Pipeline:** Exhibit metadata, media upload, GPS coordinate & geofence radius configuration, automated multilingual translation with retry logic, and neural voice synthesis with text-hash caching.
- **B3 – Multilingual Content Review & Publishing:** Audio preview, historical terminology refinement, and explicit publish approval.
- **B4 – Digital Admission Payment & 24-Hour Visiting Session Activation:** Mobile browser access, preview teasers, VietQR (PayOS) / International Card (PayPal/Stripe) checkout, webhook verification, 24h session & Session Code recovery.
- **B5 – GPS Geofence-Triggered Tour, Map Navigation & Operational Monitoring:** Proximity audio triggers, recommended walking routes, visitor density heatmaps, dwell times, storage alerts (`>85%`), and CSV/JSON telemetry export.

### 4.2 Out-of-Scope
- Removed legacy features archived in [`10-archive/UC-07(removed).md`](../11-archive/UC-07(removed).md) and [`10-archive/UC-08(removed).md`](../11-archive/UC-08(removed).md).
- Native mobile app installation (zero-install mobile web browser / PWA only).

---

## 5. Business Requirements

| Req ID | Priority | Requirement Description | Stakeholder / Owner | Acceptance Criteria |
| :--- | :---: | :--- | :--- | :--- |
| `BR-01` | `Must` | Support multiple concurrent Administrator accounts secured with cryptographic password hashing, 5-attempt 15-minute lockout, and idle/max session timeouts (`UC-02`). | Museum Administrators | Lockout triggers on 5 failed attempts; idle timeout 30m, max session 60m (or configured admin session policy). |
| `BR-02` | `Must` | Enable Administrators to create/update/deactivate exhibits (POIs), upload cover images, and set GPS coordinates & geofence radii strictly within museum boundaries (`UC-03`). | Museum Curators / Admins | Coordinates outside site bounds are rejected; deactivated POIs are hidden from visitor maps/routes while preserving assets/logs. |
| `BR-03` | `Must` | Automatically translate Vietnamese source narratives into target languages with retry logic and synthesize cached MP3 audio (`UC-04`). | Museum Curators / Admins | Unchanged text reuses cached audio; edited translation marks audio "Needs Update" until regenerated; only "Approved & Published" content goes live. |
| `BR-04` | `Must` | Lock full narratives and audio until Visitors complete digital admission payment via VietQR or card, issuing a 24-hour Visiting Session and Session Code (`UC-06`). | Museum Visitors / Finance | Unpaid visitors see only overview list, map pins, and teasers; webhook payment activates 24h access and multi-device Session Code recovery. |
| `BR-05` | `Must` | Automatically trigger voice narration in the visitor's selected language upon entering an exhibit's geofence radius and provide recommended walking routes (`UC-01`). | Museum Visitors | Entering geofence (e.g., 30m) plays narration; map displays live GPS marker and walking route. |
| `BR-06` | `Should` | Collect visitor telemetry for density heatmaps, exhibit rankings, dwell times, language demographics, storage alerts (`>85%`), and CSV/JSON export (`UC-05`). | Museum Management / Ops | Dashboard displays heatmaps/rankings; alert triggers at `>85%` storage; reports export to CSV/JSON. |

---

## 6. Assumptions, Constraints & Dependencies

- **Assumptions:** Visitors have smartphones with modern mobile browsers, GPS capability, and internet access (with browser Web Speech API fallback if audio streaming/synthesis is unavailable).
- **Constraints:** Zero-cost cloud hosting architecture (Vercel, Render, Aiven MySQL, Supabase Storage); source exhibit content is authored in Vietnamese; historical terminology must pass human admin review before publishing.
- **Dependencies:** Payment gateways (PayOS / VietQR, PayPal), OpenStreetMap / OSRM routing, Microsoft Edge Neural TTS, and AI translation providers (Render OPUS-MT / OpenRouter).

---

## 7. Glossary `[Optional]`
> **Use when:** Business domain terms or acronyms could be misinterpreted by engineering or external teams.

| Term | Definition |
| :--- | :--- |
| **POI** | Point of Interest — a digitized historical exhibit or zone on the Cu Chi Tunnels grounds. |
| **Geofence Radius** | Configured circular GPS proximity boundary (default 30m) around a POI that auto-triggers audio narration. |
| **Visiting Session** | Time-limited (24-hour) paid access pass identified by a unique Session Code for multi-device recovery. |
| **Audio Cache Hit** | Reuse of a previously synthesized MP3 file when the SHA-256 hash of the localized text is unchanged. |

---

## 8. Stakeholder Sign-Off

| Role | Name | Approval | Date |
| :--- | :--- | :--- | :--- |
| **Business Sponsor** | `[Name]` | `[Pending / Approved]` | `[YYYY-MM-DD]` |
| **Product Owner / BA** | `[Name]` | `[Pending / Approved]` | `[YYYY-MM-DD]` |

---

## 9. Recommended Diagrams `[Optional]`
> **Use when:** Visualizing business actors, scope boundaries, or current-vs-future processes.

- **Use Case Diagram:** [`use-case-diagram.md`](../09-diagrams/use-case-diagram.md)
- **Activity Diagram:** [`activity-diagram.md`](../09-diagrams/activity-diagram.md)

---

## Quality Checklist
- [x] Requirements describe *what* the business needs, not *how* to code it.
- [x] Every requirement has an ID, priority (`Must`/`Should`/`Could`), and measurable acceptance criteria.
- [x] Current state, future state, and out-of-scope boundaries are clear.
- [ ] Business Sponsor sign-off is obtained before technical design begins.

## References
- [`01-requirements/PRD.md`](../11-archive/PRD.md)
- [`01-requirements/use-cases/`](../11-archive/use-cases/)
