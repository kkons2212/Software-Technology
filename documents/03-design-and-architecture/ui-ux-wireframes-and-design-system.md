# UI/UX Wireframes & Design System

> **Phase:** 3. Design & Architecture  
> **Owner:** Product Designer / UX Lead  
> **Audience:** Product, Frontend Engineering, QA  
> **When to Use:** Before frontend build to align on user flows, visual tokens, component patterns, responsiveness, and accessibility.

---

## 1. Design Overview

| Field | Value |
| :--- | :--- |
| **Product / Feature** | Cu Chi Tunnels Smart Audio Guide (`VisitorApp` Mobile-First + `AdminPortal` Desktop-First) |
| **Designer** | `[Name]` |
| **Prototype / Figma Link** | `[URL]` |
| **Status** | `[Draft \| Ready for Dev]` |

- **Design Principles:** Minimalist, functional, high outdoor sunlight readability (`>= 7:1` WCAG AAA text contrast), monochrome neutrals paired with 4 semantic status colors—no decorative gradients, neon colors, or battery-draining animations. Maximum automation for outdoor visitors and safe control for administrators.

---

## 2. User Flows & UX Rules

1. **Visitor Journey (`ux-rules.md` Section 2):**
   - **Stage 1 — Zero-Install Access & Dynamic Language Setup (`UC-01`):** QR scan directly into web app (no registration); filter language selector strictly to `PUBLISHED` languages; zero-reload i18n (`localStorage: museum_preferred_lang`); non-blocking geolocation fallback to Main Entrance (`11.1432, 106.4631`).
   - **Stage 2 — Freemium Discovery, Payment & 24h Session Recovery (`UC-06`):** Free map, directions, and `short_description` previews; paywall modal on `"Unlock Audio Guide"` / `"Play Audio"`; VietQR or Card checkout activates 24h `SessionToken` & `SessionCode` (`CCT-...`) for cross-device restore.
   - **Stage 3 — Outdoor Navigation & Hands-Free Audio (`UC-01`):** Bottom sheet preview (`< 40vh`) with Haversine distance; auto-trigger narration when entering `poi.trigger_radius` (`10m–50m`, default `30m`) with 10-minute (600s) cooldown anti-spam debounce; closest-POI priority on overlapping geofences without interrupting active audio; automatic `Web Speech API` fallback if stream hangs `> 3.5s`.
2. **Multi-Admin Workflow (`ux-rules.md` Section 3):**
   - **Stage 1 — Auth & Lockout (`UC-02`):** Preserve username on failed login; 15-min countdown on `HTTP 423` (5 failed attempts); 30-min idle / 60-min max session.
   - **Stage 2 — POI & Two-Way Map Sync (`UC-03`):** Dragging map pin updates Lat/Lng and vice versa; radius slider (`10m–50m`) resizes `L.circle`; red error state on out-of-bounds; non-blocking `PENDING -> READY` AI worker status; 2-step safe-deletion dialog.
   - **Stage 3 — Side-by-Side Translation & Text-Audio Sync (`UC-04`):** Any text edit sets `NEEDS_UPDATE` and disables `"Approve & Publish"` until `"Regenerate Audio Guide"` completes.
   - **Stage 4 — Telemetry & Storage Health (`UC-05`):** Density heatmap, Top 10 POIs, dwell time, CSV/JSON export, and sticky storage alert banner at `>= 85%` (amber) / `>= 95%` (red).

---

## 3. Design Tokens & Visual Foundations (`ui-rules.md` Section 1)

- **Color Palette (2 Neutral Shades + 4 Semantic Status Colors):**
  - Primary Background: `#FFFFFF` (`bg-white`) / `#F8FAFC` (`bg-slate-50`)
  - Secondary Surface / Card: `#F1F5F9` (`bg-slate-100`) + `border-slate-200` (`#E2E8F0`)
  - Primary Text: `#0F172A` (`text-slate-900`), Muted Text: `#475569` (`text-slate-600`)
  - Primary Action Accent: `#1E293B` (`bg-slate-800`) or `#1D4ED8` (`bg-blue-700`)
  - Semantic Status: Success `#15803D`, Warning `#B45309`, Danger/Locked `#B91C1C`
- **Typography:** System sans-serif stack (`Inter`, `system-ui`, `-apple-system`, `Noto Sans`) with `line-height: 1.5` for multi-script support; mobile body text `>= 16px`, headings `>= 18px–20px`, secondary labels `>= 12px`.
- **Touch & Motion:** Minimum `44px x 44px` touch targets with `>= 8px` padding; only `transition-all duration-200` permitted.

---

## 4. Core Components (`ui-rules.md` Sections 2–4)

| Component | Visitor App (Mobile-First `375px–430px`) | Admin Portal (Desktop-First `min-w-[1024px]`) |
| :--- | :--- | :--- |
| **Navigation / Header** | Fixed `56px` (`h-14`) header, native-script `PUBLISHED` language selector, Unlock CTA or `CCT-...` 24h badge | Left sidebar (`w-60`) with 3 sections (POI & Geofence, Translations & Audio, Telemetry & Health) + sticky storage banner |
| **Map & Geofence** | `h-[calc(100vh-3.5rem)]` Leaflet map, `14x14px` `#1D4ED8` GPS dot, numbered pins, individual `trigger_radius` circles, `#1D4ED8` `4px` route polyline | `320px` Leaflet picker with draggable pin, `10m–50m` radius slider, Lat/Lng mono inputs, red out-of-bounds error |
| **Content & Audio** | `< 40vh` Bottom Sheet (`72x72px` thumbnail, distance, `Directions` & `Play Audio`), paywall blur, `Floating Mini Player` (`±10s`, `0.8x/1.0x/1.2x`, `Offline TTS` badge) | Side-by-side 2-column audit (read-only source vs. editable translation), inline `.mp3` preview, `Audio In Sync` / `Audio Needs Update` badges |
| **Payment & Ops** | `Checkout Modal` (`VietQR` / `Card`), `Session Code` restore box | KPI cards, `Leaflet.heat` density heatmap, flat bar charts, storage meter, `Clean Orphaned Audio`, CSV/JSON export |

---

## 5. Accessibility & Responsive Checklist `[Optional]`

- [x] High-contrast outdoor text standard specified (`#0F172A` on `#FFFFFF`, `>= 7:1` WCAG AAA).
- [x] Mobile touch targets specified at `>= 44px x 44px` with `>= 8px` padding.
- [x] Mobile (`375px–430px`) and Desktop (`>= 1024px`) layout rules defined in `ui-rules.md`.

---

## Quality Checklist
- [x] End-to-end user flows and edge states (GPS denied, weak network, out-of-bounds, `NEEDS_UPDATE`) are designed.
- [x] Design tokens (color, typography, touch targets) and reusable components are specified.
- [ ] External Figma/prototype URL linked if applicable.

## References
- [`03-guidelines/ui-rules.md`](../11-archive/ui-rules.md)
- [`03-guidelines/ux-rules.md`](../11-archive/ux-rules.md)
