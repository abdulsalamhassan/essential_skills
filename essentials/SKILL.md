---
name: essentials
description: Production-readiness standard for every app, website or system being built. Use when building, reviewing, auditing, or preparing to launch any web app, mobile app, SaaS, dashboard, ERP or landing page — covering reliability edge cases, security, cost, legal, app-store rules, visual design, UX, motion, accessibility, performance and AI-agent shortcuts. Also use when the user says "run essentials", "audit this app", "is this ready to launch", "make this look professional", or wants to add a new rule to essentials.
---

# Essentials

A growing checklist of the things that separate a professional product from a vibe-coded demo. Every rule says **why** it matters, **how** to do it, and **how to check** it, so it can be used both while building and as an audit.

## How to use this skill

There are three modes. Pick the one that matches the request.

### 1. Build mode (writing new code or screens)
Before writing, read the reference files for the layers you are touching:
- New screen or component → `visual-design.md`, `ux-patterns.md`, `motion-interaction.md`, `accessibility-i18n.md`
- New form, payment, upload or API call → `reliability.md`, `security.md`
- Anything touching paid APIs, storage, AI models or maps → `cost-control.md`
- Sign-up, data collection, subscriptions, messaging → `legal-compliance.md`
- Mobile app build → `app-store.md` as well
Apply every P0 and P1 rule that fits by default. Do not wait to be asked.

### 2. Audit mode ("run essentials", "is this ready?")
1. Find out what the product is: web, mobile, or both; who the users are; which countries; whether it takes payments, user content, or personal data. Skip rules that do not apply and say which ones you skipped.
2. Go category by category. For each applicable rule, mark **Pass / Fail / Not checked**, with evidence (file and line, screenshot, or test result). Never mark Pass from a guess.
3. Report in this order: P0 failures → P1 failures → P2 → Taste notes. Use `AUDIT-TEMPLATE.md`.
4. Offer to fix the failures, P0 first.

### 3. Grow mode ("add this to essentials")
See **Adding new rules** below.

## Severity

| Level | Meaning | Launch rule |
|---|---|---|
| **P0** | Loses money, data, users' trust, or breaks the law | Never launch with a P0 failure |
| **P1** | Users will hit it and judge the product as amateur | Fix before or right after launch |
| **P2** | Polish that makes it feel crafted | Do when time allows |
| **Taste** | Opinion, mostly from design trends. Not a rule | Apply only if it fits the brand |

Trend lists from social media mix real rules with taste. Taste items are labelled so they are never enforced as law. When a brand or design system says otherwise, the brand wins over Taste and P2.

## Categories

| File | Covers | IDs |
|---|---|---|
| `references/reliability.md` | Network failures, double submits, back navigation, interruptions, saving state, offline | REL |
| `references/security.md` | Auth, access control, secrets, uploads, abuse, supply chain, ops security | SEC |
| `references/cost-control.md` | Runaway bills from AI, maps, storage, loops, abuse | COST |
| `references/legal-compliance.md` | Privacy, terms, consent, subscriptions, messaging, IP, minors, AI disclosures | LEGAL |
| `references/app-store.md` | Apple and Google review rejections | STORE |
| `references/ai-agent-shortcuts.md` | What AI coding agents fake or skip, and how to catch it | AI |
| `references/visual-design.md` | Type, color, spacing, layout, components, AI-slop tells | VIS |
| `references/ux-patterns.md` | UX laws, navigation, forms, states, copy, onboarding | UX |
| `references/motion-interaction.md` | Micro-interactions, transitions, scroll and hero effects | MOT |
| `references/accessibility-i18n.md` | WCAG, keyboard, screen readers, RTL, languages, low bandwidth | A11Y |
| `references/performance-ops.md` | Speed, SEO, monitoring, backups, deploys, launch | PERF / OPS |
| `references/features-baseline.md` | Features every site or app is expected to have | FEAT |
| `references/design-references.md` | Products to study for each craft area | REF |

## Default stack notes

The user's default stack is **Next.js + NestJS + Supabase (Postgres)**, often deployed on Coolify/VPS. Many rules include a short stack note for it. For other stacks, apply the same principle with the equivalent tool.

## Adding new rules

The skill is meant to grow. When the user shares a new tip, video, incident or lesson:

1. **Check for duplicates.** Search all reference files for the idea. If it exists, improve that rule instead of adding a new one.
2. **Pick the category.** If it fits none, add it to the closest one. Create a new category file only when there are 5+ related rules.
3. **Write it in the standard format:**
   ```
   ### CAT-NN · Short name · P0|P1|P2|Taste
   **Why:** the failure it prevents, in one or two lines.
   **How:** the concrete fix (stack note if useful).
   **Check:** how to verify, ideally a test you can run.
   ```
4. **Verify claims.** Legal and store rules change. Look up the current source before adding, and write the date checked in the rule if it is a law or policy.
5. **Use the next free number** in that category. Never renumber old rules (audits refer to them).
6. **Log it** in `CHANGELOG.md` with the date and source.

Reject a tip (or mark it Taste) if it is only a style fashion, if it conflicts with accessibility, or if it cannot be checked.

## Ground rules when applying essentials

- Evidence over confidence. "I added error handling" is not a check; "I disabled the network and the form showed a retry message" is.
- Do not add a feature only to tick a box. A landing page does not need a password toggle.
- Legal items are a checklist, not legal advice. For real exposure (payments, health, minors, large EU/US user bases), say a lawyer should review.
