# API Specification

> **Phase:** 3. Design & Architecture  
> **Owner:** Backend Lead / API Architect  
> **Audience:** Frontend, Mobile, Backend, QA, External Integrators  
> **When to Use:** Before parallel frontend/backend implementation to lock down endpoints, schemas, auth, errors, and versioning.

---

## 1. API Overview

| Field | Value |
| :--- | :--- |
| **API Name & Version** | Smart Museum Backend API (`v1`) & Auto_Translate Live API |
| **Protocol / Style** | REST (FastAPI / OpenAPI) |
| **Base URL** | `https://smart-museum-backend.onrender.com` (proxied via `/api` on `https://cuchitunnel.vercel.app`) |
| **Swagger UI** | `https://smart-museum-backend.onrender.com/docs` |
| **Owner** | `[Team / Lead]` |

---

## 2. Authentication & Authorization

- **Admin Portal Auth:** `HttpOnly`, `SameSite=Strict` JWT cookie (`POST /api/v1/auth/login`, `GET /api/v1/auth/me`, `POST /api/v1/auth/change-password`). Brute-force protection locks account for 15 minutes after 5 consecutive failures (`HTTP 423`).
- **Visitor Content Gate:** 24-hour `VisitorSession` token / `SessionCode` (`CCT-...`) issued upon webhook-verified payment (`POST /api/v1/payments/create-checkout`, `POST /api/v1/sessions/restore`).

---

## 3. Endpoints Summary (`MVP/backend/app/controllers/`)

| Method | Path | Summary | Auth Required |
| :--- | :--- | :--- | :---: |
| `GET` | `/api/v1/languages` | List `PUBLISHED` languages for Visitor selector | `No` |
| `GET` | `/api/v1/pois` | List active POIs (filtered by published language) | `No` |
| `GET` | `/api/v1/audio/{poi_id}` | Verify 24h session & HTTP 307 redirect to Supabase MP3 CDN | `Visitor Session` |
| `GET` | `/api/v1/tour/...` | Calculate walking route (OSRM + Dijkstra fallback) | `No` |
| `POST` | `/api/v1/payments/create-checkout` | Initialize VietQR (PayOS) or PayPal checkout | `No` |
| `POST` | `/api/v1/payments/order/{order_id}/session` | Retrieve/activate session for paid order | `No` |
| `POST` | `/api/v1/payments/order/{order_id}/paypal-capture` | Capture PayPal order and activate session | `No` |
| `POST` | `/api/v1/sessions/restore` | Restore 24h Visiting Session by `SessionCode` | `No` |
| `POST` | `/api/v1/telemetry/...` | Record POI geofence trigger & dwell-time telemetry | `Visitor Session` |
| `POST` | `/api/v1/auth/login` | Admin login (sets HttpOnly JWT cookie) | `No` |
| `GET` | `/api/v1/auth/me` | Current authenticated Admin session | `Admin JWT` |
| `POST` | `/api/v1/auth/change-password` | Change Admin password | `Admin JWT` |
| `POST/PUT` | `/api/v1/admin/pois...` | Create/update POI & trigger async AI translation/TTS | `Admin JWT` |
| `POST` | `/api/v1/admin/pois/upload-image` | Upload `< 5MB` JPEG/PNG/WebP cover image to Supabase | `Admin JWT` |
| `PATCH` | `/api/v1/admin/pois/{poi_id}/visibility` | Activate/deactivate POI | `Admin JWT` |
| `POST` | `/api/v1/admin/pois/{poi_id}/retry-translations` | Retry failed AI translations for a POI | `Admin JWT` |
| `GET` | `/api/v1/admin/analytics/...` | Visitor density heatmap, rankings, dwell time, CSV/JSON export | `Admin JWT` |
| `GET` | `/api/v1/admin/system/health` | Storage capacity, DB & external service health | `Admin JWT` |
| `POST` | `/api/v1/admin/storage/clean-orphans` | Prune unreferenced audio files in storage | `Admin JWT` |

### External Translation API Contract (`Auto_Translate` — `https://translation-temporary.onrender.com`)
- **Request (`POST /translate`):**
  ```json
  {
    "text": "Xin chào, hôm nay công việc của bạn thế nào?",
    "target": "English"
  }
  ```
- **Response (`200 OK`):**
  ```json
  {
    "original_text": "Xin chào, hôm nay công việc của bạn thế nào?",
    "translated_text": "Hello, how's your work today?",
    "target_language": "English",
    "latency_ms": 124.5,
    "current_ram_mb": 182.4,
    "ram_limit_mb": 512.0
  }
  ```

---

## 4. Standard Error Format & Status Codes

| HTTP Status | Meaning | When Returned |
| :---: | :--- | :--- |
| `400` / `422` | Bad Request / Validation | Empty text, invalid payload, or GPS coordinates outside Cu Chi bounds |
| `401` / `403` | Unauthorized / Forbidden | Missing/expired Admin JWT or unpaid Visitor session on gated audio/content |
| `404` | Not Found | POI, translation, or session code does not exist |
| `423` | Locked | Admin account locked for 15 minutes after 5 consecutive failed logins |
| `500` | Internal Server Error | Unhandled backend or upstream translation failure |

---

## 5. Recommended Diagrams `[Optional]`

- **Sequence Diagram:** [`sequence-diagram.md`](../09-diagrams/sequence-diagram.md)

---

## Quality Checklist
- [x] Core endpoints, authentication mechanisms, and status codes are documented.
- [x] External Auto_Translate contract example is included.
- [ ] Full per-endpoint OpenAPI export verified against live Swagger (`/docs`).

## References
- [`02-architecture-and-mapping/API-Documentation.md`](../11-archive/API-Documentation.md)
- [`02-architecture-and-mapping/System-Architecture.md`](../11-archive/System-Architecture.md)
- [`MVP/backend/app/controllers/`](../../MVP/backend/app/controllers/)
