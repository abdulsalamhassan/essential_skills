# Accessibility & Internationalization (A11Y)

Target: **WCAG 2.2 level AA**. Accessibility is also a legal requirement in many markets (LEGAL-35) and makes the product better for everyone: outdoors in sunlight, one-handed, on a cheap phone, in a second language.

Contents: A. Perceivable · B. Operable · C. Understandable & robust · D. Languages, RTL & local context · E. Testing

---

## A. Perceivable

### A11Y-01 · Contrast · P0
Text 4.5:1, large text (≥ 24px or 18.66px bold) 3:1, icons/borders of controls 3:1. See VIS-20.

### A11Y-02 · Alt text · P0
**How:** Meaningful images get a short description of their purpose; decorative images `alt=""`; product photos describe the product; charts get a text summary.
**Check:** Every `<img>` has an `alt` attribute; screen reader reads sensible text.

### A11Y-03 · Text scales (big text) · P1
**Why:** Many users set large system fonts; fixed-height containers then cut text off.
**How:** Use `rem`, not fixed px heights on text containers; support 200% zoom without horizontal scroll; on native apps support Dynamic Type / font scale.
**Check:** Browser zoom 200% and iOS largest text size; nothing overlaps or clips.

### A11Y-04 · Captions and transcripts · P1 *(added)*
Videos with speech get captions; audio content gets a transcript.

### A11Y-05 · No information by color alone · P1
See VIS-21.

---

## B. Operable

### A11Y-06 · Keyboard navigation · P0
**Why:** Keyboard and switch users can't use mouse-only controls.
**How:** Every action reachable with Tab/Shift-Tab, Enter/Space; logical order; no keyboard traps; Escape closes dialogs; use real `<button>` and `<a>`, not clickable `<div>`.
**Check:** Unplug the mouse and complete the main flow.

### A11Y-07 · Visible focus · P0
**How:** Clear `:focus-visible` ring (2px+, good contrast); never `outline: none` without a replacement.
**Check:** Tab through the page; you always see where focus is.

### A11Y-08 · Skip to content · P2
A "Skip to main content" link as the first focusable element.

### A11Y-09 · Focus management in dialogs and routes · P1 *(added)*
Focus moves into an opened modal and returns to the trigger on close; on route change, focus moves to the new page heading. Use Radix/React Aria primitives which handle this.

### A11Y-10 · Target size · P1
Minimum 24×24px (WCAG 2.2), better 44×44 on touch. See UX-03.

### A11Y-11 · No time limits without control · P2 *(added)*
Warn before session timeouts and allow extending (WCAG 2.2.1).

### A11Y-12 · Reduced motion · P0
See MOT-01. Nothing flashes more than 3 times per second.

---

## C. Understandable & robust

### A11Y-13 · Button labels for icon-only buttons · P0
**Why:** Screen readers announce unlabelled icon buttons as just "button", a frequent cause of accessibility complaints.
**How:** `aria-label="Delete invoice"` on icon-only buttons, or visually hidden text.
**Check:** Screen reader or axe: no "button" without a name.

### A11Y-14 · Form labels and errors linked · P0
**How:** `<label for>` on every input; errors connected via `aria-describedby`; required fields marked in text, not only with color/asterisk.

### A11Y-15 · Semantic HTML & headings · P1
One `<h1>` per page, headings in order, landmarks (`<header> <nav> <main> <footer>`), lists as lists, tables with `<th>`.

### A11Y-16 · Page language and titles · P1
`<html lang="so">` / `"en"` / `"ar"` correctly; unique `<title>` per page.

### A11Y-17 · Announce dynamic changes · P2 *(added)*
Toasts and async results use `aria-live="polite"`; errors `role="alert"`.

### A11Y-18 · Accessible authentication · P2 *(added)*
WCAG 2.2: don't require memorizing or transcribing codes; allow paste and password managers; no puzzle-only CAPTCHAs.

---

## D. Languages, RTL & local context

### A11Y-19 · Externalize all text (i18n-ready) · P1 *(added)*
**Why:** Hardcoded strings make adding Somali, Arabic or English later a rewrite.
**How:** Message files (next-intl / i18next) from day one, even with one language; ICU plurals; no string concatenation for sentences.
**Check:** grep for user-visible strings in components.

### A11Y-20 · Right-to-left support for Arabic · P1 (if Arabic is offered) *(added)*
**How:** `dir="rtl"`; CSS logical properties (`margin-inline-start`, `padding-inline`, `inset-inline`) instead of left/right; mirror directional icons (arrows), not all icons; test mixed RTL + numbers.
**Check:** Switch to Arabic; layout mirrors correctly.

### A11Y-21 · Local formats · P1 *(added)*
Dates, numbers and currency via `Intl` APIs per locale; phone inputs with country codes (+252); names don't assume "first/last" structure (Somali names often have three parts); addresses flexible (many areas lack formal street addresses).

### A11Y-22 · Text expansion · P2 *(added)*
Translations can be 30–40% longer; layouts must not break (REL-41).

### A11Y-23 · Low bandwidth & low-end devices · P1 *(added)*
Test on a mid-range Android with throttled network (REL-03). Keep JS small; avoid heavy effects on these devices.

---

## E. Testing

### A11Y-24 · Automated checks in CI · P1 *(added)*
axe-core (`@axe-core/playwright`), Lighthouse accessibility ≥ 95, eslint-plugin-jsx-a11y. Automated tools find ~30–40% of issues, so manual checks are still needed.

### A11Y-25 · Manual screen reader pass · P1 *(added)*
Main flows with VoiceOver (iOS/macOS) and TalkBack (Android) or NVDA (Windows) before launch.
