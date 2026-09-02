# LopezWellnessGroup Operations Hub — Product Requirements Document

_Internal admin & operations portal for the Motherstouch spa and wellness brand._

**Status:** Live in production · **Audience:** Business stakeholders & ownership · **Last updated:** Sep 1, 2026

---

## 1. Product Overview

The **LopezWellnessGroup Operations Hub** (internally, the "LWG Admin Portal") is the single back-office system that runs the day-to-day operations of the **Motherstouch** spa brand across **8 Philippine branches**. It replaces the spreadsheets, paper logs, and manual payroll math that a multi-branch spa business would otherwise depend on, and puts sales, staffing, payroll, and reporting in one controlled, auditable place.

- **Operating company:** Lopez Wellness Group
- **Customer-facing brand:** Motherstouch (appears on payslips and printed output)
- **Branches:** BUT-01, BUT-02, TAGUM-01, LEG-01, PPS-01, CEB-01, CEB-02, CDO-01
- **Currency:** Philippine Peso (₱)

**The problem it solves.** A growing spa chain has to track therapist sessions, service sales, tips, commissions, cash advances, expenses, and payroll — per person, per branch, twice a month — while staying compliant with Philippine labor and tax rules (minimum wage, senior-citizen discounts, statutory deductions). Doing this by hand is slow, error-prone, and impossible to audit. The Hub automates the flow from **a client sitting in a chair** all the way to **a finalized payslip**, with every step recorded.

---

## 2. Goals & Objectives

1. **One source of truth** for sales, commissions, and payroll across all branches.
2. **Reduce manual work and errors** — the front desk records a session once, and it flows automatically into daily sales, commissions, and payroll.
3. **Fair, transparent therapist pay** — automated commission math, minimum-wage monitoring, and workload-balanced queueing.
4. **Financial control & accountability** — expense approvals, petty-cash tracking, and a complete audit trail of who changed what.
5. **Compliance by default** — Philippine pay-period rules, senior-citizen discounts, and statutory deductions built into the system, not bolted on.
6. **Fast at the front desk** — a dedicated tablet interface for receptionists that surfaces only what they need during a shift.

---

## 3. User Roles

Access is role-based and enforced throughout the system. Each user sees only what their role and assigned branches permit.

| Role | What they can do |
|---|---|
| **Receptionist** | Record sales and daily operational expenses; run the therapist queue; view the day summary. Own branch only. No payroll access. |
| **Therapist** | View their own payslips, commission history, and cash-advance status only. |
| **Supervisor** | Everything a receptionist can do, plus approve/reject expenses for their branch. No payroll. |
| **Manager** | Read-only across their assigned branches; can approve/reject expenses when enabled. No payroll. |
| **Admin** | Full access — user management, confidential branch data, settings, and all reports. |

Admins can also fine-tune individual permissions per user (e.g. whether someone can approve expenses, view commissions, or record sales), independent of their role.

---

## 4. Feature Areas

### 4.1 Dashboard & AI Daily Briefing
The landing screen for managers and admins: key metric cards, a per-branch performance chart, and an **AI-generated daily briefing** for each branch. Every morning the system reads the prior day's sales, commissions, and queue activity and produces a short plain-language summary per branch, so leadership can scan yesterday's performance at a glance. Admins can regenerate a briefing on demand.

### 4.2 Operations

- **Daily Sales** — Records the day's service sales and payment breakdown (cash, GCash, credit card, gift certificate, complimentary) per branch. Service counts are **auto-tallied from completed queue sessions**, so the front desk doesn't double-enter — though the totals remain manually adjustable.
- **Sales History** — Saved daily records with expandable detail and CSV export.
- **Daily Commission** — Per-therapist commission entry with a separate tips field.
- **Commission History** — Saved commission records, expandable, CSV export.
- **Expenses** — Two categories: **Category A** (daily operational — needs supervisor approval and draws down petty cash) and **Category B** (fixed/recurring like rent and utilities — feeds branch profitability reporting). Includes an approval queue.
- **Petty Cash** — Per-branch ledger with replenishment tracking and low-balance alerts.
- **Therapist Queue Management** — The operational heart of the front desk. A live, per-branch daily queue that assigns walk-in clients to therapists, **balanced by workload** (fewest sessions first) with a fairness boost for therapists who are behind on earnings. Supports client assignment, waiting slots, session cancellation with a logged reason, walk-away logging, optional blood-pressure capture, senior-citizen discounts, gift-card redemption, and printable session slips.
- **Gift Cards** — Sell and redeem single-use **service vouchers** (see §5.4), including admin-issued complimentary/promotional cards. Filterable, sortable list with CSV export and code lookup.

### 4.3 Payroll

- **Payslips** — Generated on demand from an **immutable snapshot** taken at finalization, so a payslip never changes after the fact. Search, filter, bulk-generate, and download as PDF. Shows earnings (commission per branch, tips as informational), statutory deductions (SSS, PhilHealth, Pag-IBIG), and cash-advance installments, netting to take-home pay.
- **Commissions** — Per-therapist commission summary for each pay period.
- **Cash Advances** — File a new advance, track the active one, and view installment history. Only one active advance per therapist at a time.
- **Minimum Wage Monitor** — Tracks each therapist's earnings against the applicable city minimum wage across the pay period, flagging anyone falling short — with therapist search and sortable columns.

### 4.4 People

- **Therapists** — Profiles, tenure, multi-branch assignments, with a side-panel editor.
- **Staff** — Front-desk and management profiles, plus **portal-access provisioning**: an admin can grant a login to an existing staff member (staff records and login accounts are deliberately separate).
- **Leave Credits** — Tracks Service Incentive Leave, maternity, and paternity balances, with bulk grant and adjustment tools.

### 4.5 Branches
Full branch directory with a **public tier** (all roles) and a **confidential tier** visible to admins only (rent, landlord, lease, permits, construction cost). Add, edit, and close branches.

### 4.6 Services
The service menu with add/edit/deactivate, **per-branch price overrides**, and a complete **price-change history** — every price change is logged automatically.

### 4.7 Reports & Accountability

- **Reports Hub** — 11 report types, filterable by date range and branch:
  1. Branch performance comparison
  2. Therapist sales & commission (flags consecutive declining periods)
  3. Payroll summary per pay period
  4. Expense analysis (Cat A + B, month-over-month)
  5. Petty cash utilization
  6. Service popularity & revenue
  7. Cash-advance tracker
  8. Branch profit & loss (12-month rolling)
  9. Employee tenure & headcount
  10. Price history & pricing audit
  11. Promotional / complimentary card cost (admin only) — the real marketing cost per campaign
- **Day Summary** — A single-day recap of sessions, therapists, revenue, and cancelled sessions.
- **Audit Log** (admin) — Who changed what across front-desk activity, with automatic 6-month retention.

### 4.8 Settings & Configuration
- **Settings** — Commission rates, statutory deduction tables, per-branch VAT status, user management, and thresholds.
- **Holiday Calendar** — Public holiday management.
- **City Rates** — Minimum-wage rates per city.

### 4.9 Front Staff Mode
A dedicated **tablet interface** for receptionists — a bottom tab bar instead of the admin sidebar, surfacing only the six things a front desk needs during a shift: Queue, Sales, Expenses, Commission, Day Summary, and Gift Cards. Receptionists are routed here automatically, with touch-friendly forms sized for tablets.

---

## 5. Key Business Rules

### 5.1 Commission
- Default **30%** of total sales (admin-editable), with per-therapist overrides.
- Multi-branch therapists: all sales are summed across branches first, then the rate is applied.
- **Tips** are recorded separately and paid daily — shown on the payslip for information only, never included in net pay.

### 5.2 Pay Periods (semi-monthly)
Two cut-offs per month — the **11th–25th**, and the **26th–10th** of the following month. Pay periods are pre-loaded, and the system always knows the "current" period by date.

### 5.3 Senior-Citizen Discount (RA 9994)
A per-client checkbox applies the legally mandated 20% senior discount to every service on that visit. The exact math depends on whether the branch is VAT-registered, and the discounted price flows correctly into sales, therapist earnings, and commission.

### 5.4 Gift Cards
Single-use **service vouchers** — a card names a *service*, not a peso amount. When redeemed, the credit equals that service's current menu price (capped at the session total; any excess is forfeited). Two types share one system:
- **Sold cards** — sold by the front desk; a liability until redeemed.
- **Complimentary / promotional cards** — issued free by admins for marketing campaigns; they carry no financial value at issuance and are tracked as a **separate, distinct marketing cost** from sold cards. Therapist commission is still paid on redemption — that commission *is* the campaign's real cost, captured in the promo-cost report.

---

## 6. Security & Compliance

- **Two-layer access control** — every restriction is enforced both in the application and at the database level.
- **Confidential branch data** (rent, leases, permits) is admin-only.
- **Complete audit trail** — write operations are logged with the acting user; front-desk activity is fully covered, and logs are retained for six months.
- **Soft deletes** — employees, services, and branches are never hard-deleted, preserving history.
- **Data protection** — government IDs are encrypted, and row-level security scopes every user to only their permitted branches.

---

## 7. Out of Scope / Roadmap

Deliberately deferred, and candidate items for future phases:

- Capture of BIR/OSCA senior-citizen ID details and a dedicated senior-discount report.
- PWD discount (same 20% rule, separate flag).
- Ranking flagged (behind-on-earnings) therapists by how far behind they are, rather than a simple yes/no flag.
- Richer report filters (branch and pay-period selectors on every report).
- VAT/BIR treatment of complimentary gift cards — to be confirmed with the accountant.

---

_This PRD reflects the system as shipped to production as of September 1, 2026. It documents the features built to date and is intended as a shared reference for ownership and stakeholders; it is not a technical specification._
