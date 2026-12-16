# Performance, SEO & Operations (PERF / OPS)

None of the source videos covered this, but it's where many launched apps fail: they're slow, invisible to search, nobody notices when they break, and there's no working backup. *(This whole file was added from research.)*

---

## A. Performance

### PERF-01 · Core Web Vitals pass · P1
**Why:** Speed drives conversion and Google ranking.
**How:** Targets: LCP < 2.5 s, INP < 200 ms, CLS < 0.1. Measure on mobile.
**Check:** PageSpeed Insights / Lighthouse mobile on key pages.

### PERF-02 · Optimized images · P1
`next/image` or equivalent: correct sizes, WebP/AVIF, lazy below the fold, `priority` on the hero image, dimensions set.

### PERF-03 · Small JavaScript bundles · P1
Analyze bundles (`@next/bundle-analyzer`); dynamic-import heavy components (charts, editors, maps); avoid importing whole libraries.

### PERF-04 · Caching strategy · P1
Static assets with long cache + hashed names; CDN in front; server data cached where safe (ISR, Redis); HTTP caching headers set.

### PERF-05 · Database indexes and query limits · P1
See COST-11, COST-12. Every list query paginated.

### PERF-06 · Large lists virtualized · P2
Render only visible rows for lists over a few hundred items (TanStack Virtual).

### PERF-07 · Fonts don't block or shift · P2
`font-display: swap` with size-adjusted fallbacks (`next/font` does this); subset fonts.

### PERF-08 · Background jobs for slow work · P1
Emails, PDFs, exports, AI batches and image processing run in a queue (BullMQ), not inside the request.

---

## B. SEO & sharing (public sites)

### PERF-09 · Metadata per page · P1
Unique title (≤ 60 chars) and description (≤ 155) per page; canonical URLs.

### PERF-10 · Sitemap and robots.txt · P1
Generated sitemap; robots.txt that doesn't block the site (and does block admin/staging).

### PERF-11 · Open Graph previews · P1
See VIS-46. Test in WhatsApp, LinkedIn, X.

### PERF-12 · Structured data · P2
JSON-LD for organization, products, FAQs, articles where relevant.

### PERF-13 · Staging is not indexed · P1
`noindex` and/or password on staging and preview deployments.

### PERF-14 · Updated dates on content · P2
Show "Last updated" on docs, policies and articles; helps trust and SEO.

---

## C. Monitoring & observability

### OPS-01 · Error tracking · P0
**Why:** Without it, you only learn about bugs from angry users.
**How:** Sentry (or similar) on frontend and backend, with release versions and source maps; alerts for new errors.
**Check:** Throw a test error in production; an alert arrives.

### OPS-02 · Uptime monitoring · P0
External checks every 1–5 min on the main URL and a `/health` endpoint (Uptime Kuma, Better Stack, UptimeRobot); alerts to phone/WhatsApp/email.

### OPS-03 · Structured logs · P1
JSON logs with request IDs; searchable; retention set; no secrets (SEC-28).

### OPS-04 · Product analytics on key events · P2
Track signup, activation and core actions to know if the product works for users (privacy-respecting, LEGAL-13).

---

## D. Data safety

### OPS-05 · Backups that have been restored · P0
**Why:** A backup never tested is a hope, not a backup. AI agents and bad migrations do wipe databases (AI-10).
**How:** Automated daily backups (Supabase PITR on paid plans, or `pg_dump` to separate storage); retention ≥ 7–30 days; at least one copy off the main provider; **restore test monthly**.
**Check:** Restore last night's backup to a scratch database and query it.

### OPS-06 · Environment separation · P0
Separate dev, staging and production databases, keys and buckets; production credentials never on developer laptops or in agents' environments.

### OPS-07 · Soft delete for important records · P1
`deleted_at` instead of hard delete for invoices, users and orders; recoverable mistakes; audit trail.

### OPS-08 · Migrations are reversible and reviewed · P1
Every migration tested on a copy of production data first; destructive changes in two steps (stop using → remove later).

---

## E. Deploy & launch

### OPS-09 · CI runs tests, types and lint · P1
Every PR: typecheck, lint, tests, build. Main is protected (SEC-37).

### OPS-10 · Rollback in one step · P1
Know how to roll back a bad deploy in minutes (Coolify/Vercel previous deployment, tagged Docker images).

### OPS-11 · Feature flags for risky features · P2
Ship hidden, enable gradually, kill-switch if broken.

### OPS-12 · Health checks and graceful shutdown · P2
`/health` endpoint used by the deploy platform; in-flight requests finish before restart (zero-downtime deploys).

### OPS-13 · New-version detection in the client · P2
Long-open tabs learn about new deploys and prompt to reload (REL-29).

### OPS-14 · Email deliverability · P1
SPF, DKIM, DMARC set for your sending domain; transactional emails from a proper provider (Resend, Postmark, SES), not from Gmail.

### OPS-15 · Domain & certificate renewal · P1
Auto-renew domains and TLS; calendar reminders; registrar lock (SEC-40).

### OPS-16 · Status and support channel · P2
A way for users to report problems (support email, WhatsApp, in-app), and a status page for B2B products.

### OPS-17 · Launch checklist run · P0
Before launch, run the essentials audit: zero P0 failures.
