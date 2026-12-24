# Code Review & Pull Request Template

> **Phase:** 4. Execution & Development  
> **Owner:** Engineering Lead  
> **Audience:** Pull Request Authors & Code Reviewers  
> **When to Use:** Place in `.github/pull_request_template.md` and use for every code change to enforce quality, security, and Definition of Done.

---

## 1. Pull Request Summary

- **Related User Story / Task:** `[e.g., US 01.1 / TSK-01.1.1 / REF-01.1]`
- **Change Type:** `[Feature | Bug Fix | Refactor | Docs | Chore]`
- **Summary of Changes:** `[1–3 sentences explaining what changed and why.]`

---

## 2. How Was This Tested?

- [ ] Backend unit tests (`pytest --cov=app --cov-fail-under=80` in `MVP/backend`)
- [ ] Frontend unit tests (`npx vitest run` in `MVP/frontend`)
- [ ] Static & architecture checks (`check_architecture.py`, `check_sise_rules.py`, `check_frontend_rules.js`, `ruff`, `black`, `eslint`)
- [ ] Manual verification steps:
  1. `[Step 1]`
  2. `[Step 2]`

---

## 3. Author & Reviewer Checklist (Definition of Done — `dev-rules.md` & `refactor-rules.md`)

- [ ] **3-Tier Layering:** Controllers call Services only; Services call Repositories/Integrations only (passes `scripts/check_architecture.py`).
- [ ] **SISE Compliance (`refactor-rules.md`):** Layer 2/3 functions satisfy $M \le 6$, $K \le 2$, nesting depth $\le 3$, ternary depth $\le 1$, and explicit unified return.
- [ ] **1-to-1 Unit Tests:** Paired unit test file added/updated per module/component; $\ge 80\%$ backend coverage preserved.
- [ ] **Security & Guardrails:** No hardcoded secrets (passes Gitleaks); `# SECURITY-INVARIANT`, `# PERF-CRITICAL`, and `# FALLBACK-LOGIC` tags preserved; JIT DB connections (open-query-close immediately).
- [ ] **Docs:** `Code-mapping.md`, `API-Documentation.md`, or `tasks.md` updated if behavior/contracts changed.

---

## 4. Code Review Guidelines (For Reviewers)

- **What to Prioritize:** 3-tier boundary integrity, SISE predictability, security invariants (auth lockout, paywall gating, bounding-box validation), and 1-to-1 test coverage over formatting (handled by Black, Ruff, and ESLint in `.github/workflows/ci.yml`).
- **Feedback Etiquette:** `[Label optional suggestions as nit:, explain why, and approve promptly once blocking items are resolved.]`

---

## 5. Screenshots, Migrations & Rollback Notes `[Optional]`

- **UI Before / After:** `[Attach screenshots if VisitorApp or AdminPortal UI changed]`
- **DB Migration / Schema:** `[Confirm compatibility with MVP/backend/scripts/mysql_schema.sql]`
- **Rollback Plan:** `[Revert PR on main]`

---

## Quality Checklist
- [x] PR checklist aligns with `.github/workflows/ci.yml`, `dev-rules.md`, and `refactor-rules.md`.
- [x] Automated CI checks (lint, AST architecture, tests, Gitleaks) are paired with human review.

## References
- [`03-guidelines/dev-rules.md`](../11-archive/dev-rules.md)
- [`03-guidelines/refactor-rules.md`](../11-archive/refactor-rules.md)
- [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml)
