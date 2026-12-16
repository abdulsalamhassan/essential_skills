# Baseline Features (FEAT)

Features users quietly expect. Missing ones make a product feel unfinished. **Only add what fits the product**: a landing page doesn't need a password toggle; an ERP doesn't need confetti.

Legend: **W** = websites/landing pages · **A** = web apps/SaaS/ERP · **M** = mobile apps

| ID | Feature | For | Priority | Note |
|---|---|---|---|---|
| FEAT-01 | Site search | W A | P1 for content/data-heavy | Search with results highlighting; ⌘K in apps (UX-37) |
| FEAT-02 | Dark mode toggle | A M | P2 | Follow system by default, allow override (VIS-65) |
| FEAT-03 | Contact button / support channel | W A M | P1 | Visible everywhere; WhatsApp is often preferred in Somalia/East Africa |
| FEAT-04 | Loading animations | A M | P1 | Skeletons (MOT-27) |
| FEAT-05 | Sticky header | W A | P2 | Shrinks on scroll (UX-31) |
| FEAT-06 | Cookie banner | W | P1 if tracking | Or avoid with cookieless analytics (LEGAL-12) |
| FEAT-07 | Hover states | W A | P1 | UX-40 |
| FEAT-08 | Progress bars | A M | P1 | Uploads, multi-step flows (UX-07, UX-41) |
| FEAT-09 | Password visibility toggle | A M | P2 | UX-22 |
| FEAT-10 | Mobile menu | W A | P0 | Works with keyboard and closes on route change |
| FEAT-11 | Copy buttons | A | P2 | On IDs, links, codes, API keys (MOT-23) |
| FEAT-12 | FAQ section | W | P2 | Answers real objections; FAQ schema (PERF-12) |
| FEAT-13 | Back to top | W | P2 | Long pages only |
| FEAT-14 | Confirm modals | A M | P1 | For irreversible actions; undo for the rest (UX-25) |
| FEAT-15 | Updated dates | W | P2 | PERF-14 |
| FEAT-16 | Print stylesheet | A | P2 (P1 for invoices/reports) | `@media print`: hide nav, show full content, page breaks |
| FEAT-17 | Skip to content | W A | P2 | A11Y-08 |
| FEAT-18 | UTM tracking | W | P2 | Capture campaign params at signup to know which channels work |
| FEAT-19 | Error state | A M | P0 | UX-15 |
| FEAT-20 | Success state | A M | P1 | UX-16 |
| FEAT-21 | Custom 404 / 500 pages *(added)* | W A | P1 | Helpful message + way home + search |
| FEAT-22 | Account settings & profile *(added)* | A M | P1 | Change email/password, sessions, delete account (STORE-11) |
| FEAT-23 | Notifications center & preferences *(added)* | A M | P2 | Per-type controls (UX-42) |
| FEAT-24 | Data export (CSV/PDF) *(added)* | A | P1 for business apps | Users own their data (LEGAL-07) |
| FEAT-25 | Bulk actions *(added)* | A | P2 | Select many rows → act; essential in admin/ERP tables |
| FEAT-26 | Filters, sort, saved views *(added)* | A | P1 for tables | State in URL (REL-25) |
| FEAT-27 | Audit trail / activity log *(added)* | A | P1 for multi-user business apps | SEC-16 |
| FEAT-28 | Roles & permissions UI *(added)* | A | P1 for multi-user apps | SEC-10 |
| FEAT-29 | Onboarding checklist *(added)* | A | P2 | UX-11 |
| FEAT-30 | Help / docs links in context *(added)* | A | P2 | "?" tooltips near complex fields |
| FEAT-31 | Language switcher *(added)* | W A M | P1 where users are multilingual | Somali / English / Arabic (A11Y-19) |
| FEAT-32 | Offline indicator *(added)* | A M | P2 | UX-17 |
| FEAT-33 | Status page *(added)* | A | P2 for B2B | OPS-16 |
| FEAT-34 | Invite teammates *(added)* | A | P1 for team SaaS | Email/link invites with roles and expiry |
| FEAT-35 | Keyboard shortcuts *(added)* | A | P2 | UX-37 |
