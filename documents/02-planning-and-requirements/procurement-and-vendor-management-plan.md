# Procurement & Vendor Management Plan

> **Phase:** 2. Planning & Requirements  
> **Owner:** Project Manager / Procurement Lead  
> **Audience:** Finance, Legal, Security, Technical Leads, Vendors  
> **When to Use:** Whenever the project acquires third-party SaaS, cloud infrastructure, licenses, or external contractors/agencies.

---

## 1. Document Control & Purpose

| Field | Value |
| :--- | :--- |
| **Project Name** | Cu Chi Tunnels Smart Multilingual Audio Guide & Interactive Map System |
| **Procurement Owner** | `[Name, Role]` |
| **Status** | `[Draft \| Approved]` |
| **Last Updated** | `[YYYY-MM-DD]` |

- **Purpose:** Catalog the external cloud services, APIs, and third-party providers used by the system along with their documented hosting tiers and technical fallback/exit strategies.

---

## 2. Items & Services to Procure (Documented Third-Party Services)

| Item / Service | Justification | Tier / Budget | Contract Type | Target Date | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Vercel** | Frontend SPA hosting & `/api` reverse proxy (`cuchitunnel.vercel.app`) | Hobby (Free Tier) | `[Subscription]` | `[YYYY-MM-DD]` | `[Infra Lead]` |
| **Render.com** | Backend FastAPI hosting (`smart-museum-backend.onrender.com`, Singapore) & OPUS-MT translation host | Free Web Service | `[Subscription]` | `[YYYY-MM-DD]` | `[Infra Lead]` |
| **Aiven Cloud (MySQL 8.0)** | Managed relational database (`smart_museum`, Singapore) | Free Tier | `[Subscription]` | `[YYYY-MM-DD]` | `[Infra Lead]` |
| **Supabase Storage** | Persistent S3-compatible object storage (`museum-media`, 1GB) & CDN | Free Tier | `[Subscription]` | `[YYYY-MM-DD]` | `[Infra Lead]` |
| **OpenRouter AI Gateway** | Fallback neural translation (`openrouter/free`) | Free Tier (`$0`) | `[API Key]` | `[YYYY-MM-DD]` | `[Backend Lead]` |
| **Microsoft Edge-TTS** | Neural voice synthesis for multilingual `.mp3` narrations | Free (`edge-tts`) | `[Public Service]` | `[YYYY-MM-DD]` | `[Backend Lead]` |
| **PayOS (VietQR) & PayPal** | Domestic VietQR & international card admission payment gateways | `[TBD]` | `[Merchant / API]` | `[YYYY-MM-DD]` | `[Backend Lead]` |
| **OpenStreetMap & OSRM** | Outdoor map tiles & pedestrian walking route calculation | Free / Open Data | `[Public Service]` | `[YYYY-MM-DD]` | `[Frontend/Backend]` |

---

## 3. Vendor Evaluation & Selection Criteria

| Criterion | Weight (%) | Evaluation Focus |
| :--- | :---: | :--- |
| **Technical & Functional Fit** | `[35%]` | `[Meets PRD/NFR requirements and integration standards]` |
| **Security & Compliance** | `[25%]` | `[SOC 2 / ISO 27001, data residency, DPA]` |
| **Total Cost of Ownership (TCO)** | `[25%]` | `[Licensing, implementation, scaling, and exit costs]` |
| **Support & SLA** | `[15%]` | `[Uptime SLA, response times, account support]` |

---

## 4. Roles, Approvals & Governance

| Role | Responsibility |
| :--- | :--- |
| **Project Manager** | `[Timeline alignment, SOW tracking, deliverable acceptance]` |
| **Technical Reviewer** | `[Architecture fit, API/data contract review]` |
| **Security / Legal** | `[InfoSec review, DPA, MSA/SOW terms]` |
| **Finance Approver** | `[Budget sign-off, PO issuance, invoice approval]` |

---

## 5. Vendor Performance & SLA Monitoring

- **KPIs Tracked:** `[On-time milestone delivery, uptime vs. SLA, defect resolution time]`
- **Review Cadence:** `[Monthly operational check-in / Quarterly business review]`
- **Escalation Path:** `[PM & Vendor AM → Sponsor & Vendor Director → Legal / Contract Remedy]`

---

## 6. Vendor Risk & Exit / Contingency Plan `[Optional]`
> **Use when:** Relying on a critical single-source vendor or regulated data processor.

| Risk | Impact | Mitigation / Exit Strategy (Documented in Repo) |
| :--- | :---: | :--- |
| **Primary Render OPUS-MT translation outage or cold-start timeout** | `M` | 600s `/health` keep-alive ping + automatic fallback to OpenRouter (`openrouter/free`) via `TRANSLATION_PROVIDERS_ORDER=render_api,openrouter`. |
| **Edge-TTS synthesis or CDN streaming outage** | `M` | SHA-256 text-hash audio cache reuse + automatic client-side Web Speech API fallback on visitor mobile browsers. |
| **OSRM walking route service unavailable** | `M` | Fallback to internal Cu Chi trail network graph (Dijkstra shortest path over 38 Bến Dược trail nodes in `wayfinding_service.py`). |
| **Aiven Cloud MySQL unavailability / local dev** | `H` | Standard SQLAlchemy 2.0 + MySQL 8.0 DDL (`mysql_schema.sql`); local Docker Compose MySQL (`MVP/docker-compose.yml`) available as portable fallback. |
| **Supabase 1GB storage limit reached** | `M` | Automated `>85%` storage capacity alert + admin orphan audio pruning tool (`UC-05`). |

---

## Quality Checklist
- [x] Documented third-party services and fallback/exit strategies are listed.
- [ ] Budgets, evaluation weights, and formal vendor SLAs are confirmed.

## References
- [`02-architecture-and-mapping/System-Architecture.md`](../11-archive/System-Architecture.md)
- [`04-infrastructure-and-setup/Database-Setup.md`](../10-infrastructure-and-setup/Database-Setup.md)
- [`04-infrastructure-and-setup/Payment-Setup.md`](../10-infrastructure-and-setup/Payment-Setup.md)
- [`04-infrastructure-and-setup/Translation-Setup.md`](../10-infrastructure-and-setup/Translation-Setup.md)
