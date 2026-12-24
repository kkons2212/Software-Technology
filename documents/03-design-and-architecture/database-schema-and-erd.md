# Database Schema & Data Model (ERD)

> **Phase:** 3. Design & Architecture  
> **Owner:** Data / Backend Lead  
> **Audience:** Backend Engineers, Data Engineers, DBAs, Security  
> **When to Use:** Before writing migrations or data pipelines to define entities, relationships, keys, indexes, and data governance.

---

## 1. Purpose & Boundary

| Field | Value |
| :--- | :--- |
| **Database / Store** | MySQL 8.0+ (InnoDB, `utf8mb4_unicode_ci`, `time_zone = '+07:00'`) — Aiven Cloud (`smart_museum`) / Local Docker |
| **Owner** | `[Team / Lead]` |
| **Status** | `[Draft \| Approved]` |
| **Last Updated** | `[YYYY-MM-DD]` |

- **Scope:** Authoritative relational schema for the Cu Chi Tunnels Smart Audio Guide System (8 normalized tables defined in `MVP/backend/scripts/mysql_schema.sql` and `02-architecture-and-mapping/Database-Schema-ERD.md`).

---

## 2. Entities & Relationships (ERD)

<img width="2000" alt="Smart-aduio-guide" src="https://github.com/user-attachments/assets/08dc8d8a-f354-44dd-8b72-4dd2effcbdaa" />

- **Key Relationships:**
  - `User (1) → Audit (N)`: `Audit.UserName → User.UserName` (`ON DELETE RESTRICT`)
  - `User (1) → POI (N)`: `POI.Create_by → User.UserName` (`ON DELETE SET NULL`)
  - `POI (1) → POITranslation (N)`: `POITranslation.PoiID → POI.PoiID` (`ON DELETE RESTRICT`)
  - `LanguageCode (1) → POITranslation (N)`: `POITranslation.LanguageID → LanguageCode.LanguageID` (`ON DELETE RESTRICT`)
  - `User (1) → POITranslation (N)`: `POITranslation.Review_by → User.UserName` (`ON DELETE RESTRICT`)
  - `Transaction (1) → VisitorSession (1)`: `VisitorSession.TransactionID → Transaction.TransactionID` (`UNIQUE`, `ON DELETE RESTRICT`)
  - `LanguageCode (1) → VisitorSession (N)`: `VisitorSession.PreferredLanguage → LanguageCode.LanguageID` (`ON DELETE RESTRICT`)
  - `VisitorSession (1) → POITrigger (N)` & `POI (1) → POITrigger (N)`: (`ON DELETE RESTRICT`)

---

## 3. Table Summary (8 Tables)

| Table | Primary Key | Purpose |
| :--- | :--- | :--- |
| `User` | `UserName` (`VARCHAR(20)`) | Admin accounts, `Password_hash`, `Is_Active`, `FalsedAttempts`, `Lockeduntil` |
| `Audit` | `AuditID` (`VARCHAR(20)`) | Auth & admin audit logs (`SUCCESS`, `FAILED`, `LOCKED`) |
| `LanguageCode` | `LanguageID` (`VARCHAR(20)`) | Supported language catalog (`vi`, `en`, `ja`, `ko`, `zh`, etc.) |
| `POI` | `PoiID` (`VARCHAR(20)`) | Exhibits with `Latitude`, `Longitude`, `Radius` (`10..50`m, default `30`), `Image_Url`, `Is_Active` |
| `POITranslation` | `StranID` (`VARCHAR(20)`) | Localized content, `Status` (`PENDING`, `DRAFT`, `NEEDS_UPDATE`, `PUBLISHED`, `FAILED`), `Audio_url`, `Duration`, `File_size` |
| `Transaction` | `TransactionID` (`VARCHAR(20)`) | Payment records (`PayAmount`, `Currency`, `PaymentGateway`, `Status`: `PENDING`, `PAID`, `EXPIRED`, `FAILED`, `Paid_at`) |
| `VisitorSession` | `SessionID` (`VARCHAR(20)`) | 24h visitor passes (`SessionCode`, `SessionToken`, `Status`: `ACTIVE`/`EXPIRED`, `Activate_at`, `Expire_at`) |
| `POITrigger` | `TriggerID` (`VARCHAR(20)`) | Telemetry events (`DwellTime`, `Trigger_at`, `SessionID`, `PoiID`) |

*(Full column-level data dictionary and `CREATE TABLE` DDL are in [`02-architecture-and-mapping/Database-Schema-ERD.md`](../11-archive/Database-Schema-ERD.md) and [`MVP/backend/scripts/mysql_schema.sql`](../../MVP/backend/scripts/mysql_schema.sql).)*

---

## 4. Indexing & Validation Rules

- **Unique & Composite Indexes:** `UQ_User_Email`, `UQ_POITranslation_PoiID_LanguageID`, `UQ_VisitorSession_SessionCode`, `UQ_VisitorSession_SessionToken`, `UQ_VisitorSession_TransactionID`, `idx_POI_Coordinates (Latitude, Longitude)`, `idx_POITranslation_Status`, `idx_Transaction_Status_Create_at`, `idx_VisitorSession_Status_Expire`, `idx_POITrigger_Trigger_at`.
- **Check Constraints (MySQL 8.0.16+):**
  - `POI.Latitude BETWEEN -90 AND 90`, `POI.Longitude BETWEEN -180 AND 180`, `POI.Radius BETWEEN 10 AND 50`
  - `Transaction.PayAmount >= 0`, `CHK_Transaction_Paid_at` (`Paid_at IS NOT NULL` iff `Status = 'PAID'`)
  - `VisitorSession`: `Expire_at > Activate_at`
  - `POITrigger.DwellTime >= 0`

---

## 5. Recommended Diagrams `[Optional]`

- **Entity-Relationship Diagram (ERD):** [`erd-diagram.md`](../09-diagrams/erd-diagram.md)

---

## Quality Checklist
- [x] All 8 entities, primary/foreign keys, and cardinalities are documented.
- [x] Query patterns are backed by explicit indexes and MySQL 8.0 `CHECK` constraints.
- [ ] Retention/archival policies specified by stakeholders.

## References
- [`02-architecture-and-mapping/Database-Schema-ERD.md`](../11-archive/Database-Schema-ERD.md)
- [`MVP/backend/scripts/mysql_schema.sql`](../../MVP/backend/scripts/mysql_schema.sql)
