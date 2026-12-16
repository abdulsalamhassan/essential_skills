# Essentials Audit: <App name>

**Date:** YYYY-MM-DD · **Version/commit:** … · **Audited by:** …

## Scope
- Platform: web / iOS / Android
- Users and countries: …
- Handles: payments ☐ personal data ☐ user content ☐ minors ☐ AI features ☐ messaging ☐
- Categories skipped and why: …

## Verdict
**Launch-ready:** Yes / No (any P0 failure = No)

| Severity | Fail | Pass | Not checked |
|---|---|---|---|
| P0 | | | |
| P1 | | | |
| P2 | | | |

## P0 failures (fix before launch)
| ID | Rule | Evidence | Fix |
|---|---|---|---|
| SEC-11 | Row-level security | `invoices` table has RLS off (Supabase advisor) | Enable RLS + owner policy |

## P1 failures
| ID | Rule | Evidence | Fix |
|---|---|---|---|

## P2 / polish
| ID | Rule | Note |
|---|---|---|

## Taste notes
Optional suggestions that depend on brand.

## Not checked
Rules that apply but couldn't be verified, and what's needed to verify them.
