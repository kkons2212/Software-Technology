# User Manual & Knowledge Base

> **Phase:** 6. Operations, Monitoring & Maintenance  
> **Owner:** Product / Technical Writer / Support  
> **Audience:** End Users, Admins, Customer Support  
> **When to Use:** Maintained for external or internal users to onboard quickly, complete core workflows, and self-serve common issues.

---

## 1. Introduction & Audience

- **Product / System:** Cu Chi Tunnels Smart Multilingual Audio Guide & Interactive Map System (`https://cuchitunnel.vercel.app`)
- **Who Should Use This Guide:** Museum Visitors (mobile browser) and Museum Administrators / Curators (desktop Admin Portal).
- **Document Scope:** Covers Visitor tour access, payment, 24h session recovery, and GPS audio navigation (`UC-01`, `UC-06`), plus Admin exhibit, translation, and telemetry workflows (`UC-02`–`UC-05`).

---

## 2. Prerequisites & Quick Start (5 Minutes)

### Prerequisites
- **Visitors:** Smartphone with a modern mobile web browser, GPS/Location enabled, and internet connection (no app download required).
- **Administrators:** Desktop browser (`min-w-[1024px]`) and an active Administrator account (`UC-02`).

### Getting Started (Visitors)
1. **Open the Web App:** Scan the site QR code or navigate to `https://cuchitunnel.vercel.app`.
2. **Select Your Language:** Choose an available published language from the top header dropdown (`Tiếng Việt`, `English`, `日本語`, `한국어`, `中文`, etc.).
3. **Explore & Unlock:** Browse the interactive map, view free exhibit summaries, or tap **"Unlock Audio Guide"** to complete payment via **VietQR** or **Card (PayPal)** and receive your **24-hour Session Code** (`CCT-...`).

---

## 3. Core Features & How-To Guides

### Feature 1: Hands-Free GPS Audio Tour & Walking Directions (Visitors — `UC-01`)
1. Allow browser location permission so your blue GPS dot appears on the map.
2. Tap any numbered exhibit pin to open the preview bottom sheet and tap **"Directions"** to display the walking route.
3. With an active 24-hour session, walking within an exhibit's geofence radius (default `30m`) automatically starts the audio narration in the bottom **Floating Mini Player** (`±10s` seek, `0.8x / 1.0x / 1.2x` speed).

### Feature 2: Restoring a 24-Hour Session on Another Device (Visitors — `UC-06`)
1. Open the **"Restore Tour Session"** option in the header or Checkout Modal.
2. Enter your `SessionCode` (`CCT-...`) and tap **"Restore"**.
3. If your 24-hour window is still active, full narratives and audio playback unlock immediately without repaying.

### Feature 3: Managing Exhibits & Publishing Translations (Admins — `UC-03`, `UC-04`)
1. Log in at the Admin Portal (note: 5 consecutive failed logins lock the account for 15 minutes).
2. Create or edit a POI with Vietnamese source text, cover image (`< 5MB`), map pin inside Cu Chi boundaries, and geofence radius (`10m–50m`).
3. Wait for async AI translation & Edge-TTS synthesis (`PENDING` → `READY`). If you edit any translated text (`NEEDS_UPDATE`), click **"Regenerate Audio Guide"** before **"Approve & Publish"** becomes enabled.

### Feature 4: Monitoring Telemetry & Storage Health (Admins — `UC-05`)
1. Open **Telemetry, Traffic & System Health** to view the visitor density heatmap, Top 10 POIs, dwell times, and language breakdown, or export reports to **CSV / JSON**.
2. If the sticky storage warning banner appears (`>= 85%` capacity), click **"Clean Orphaned Audio"** to prune unused audio files.

---

## 4. Troubleshooting & Common Issues

| Symptom / Error | Likely Cause | How to Fix |
| :--- | :--- | :--- |
| **Map centers at Main Entrance instead of current location** | GPS permission denied or device outside Cu Chi site | Enable browser Location permission and tap the bottom-right **"Locate Me"** button. |
| **Audio switches to "Offline TTS" robot voice** | Weak 3G/4G cellular coverage caused MP3 stream to hang `> 3.5s` | Normal automatic fallback (`Web Speech API`); MP3 streaming resumes when signal improves. |
| **Admin login returns `HTTP 423` / disabled button** | 5 consecutive failed login attempts | Wait for the **15-minute** lockout countdown timer to expire, then retry. |
| **"Approve & Publish" button is disabled in Translation Audit** | Translation text was edited (`NEEDS_UPDATE`) and no longer matches audio | Click **"Regenerate Audio Guide"** and wait for synthesis to finish. |

---

## 5. Account, Billing & Support Escalation `[Optional]`

- **Roles & Permissions:** 2-actor model — **Museum Visitors** (public map + paid 24h session) and **Museum Administrators** (unified full-access portal).
- **Support Channels:** `[Email support@example.com, help portal URL, support hours]`

---

## Quality Checklist
- [x] Written in plain, jargon-free language from Visitor and Admin perspectives.
- [x] Quick-start steps cover zero-install onboarding and 24h session activation.
- [x] Common errors (GPS denied, weak network TTS fallback, 423 lockout, `NEEDS_UPDATE`) are documented.

## References
- [`01-requirements/use-cases/`](../11-archive/use-cases/)
- [`03-guidelines/ux-rules.md`](../11-archive/ux-rules.md)
