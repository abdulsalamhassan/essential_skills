# Legal & Compliance (LEGAL)

> This is a builder's checklist, not legal advice. Laws depend on where **your users** are, not only where you are. If you take payments, handle health/financial data, serve children, or have many EU/US users, have a lawyer review before launch. Rules marked with a date were checked then; re-check before relying on them.

**Which laws apply?** Start with the users' countries:
- **Somalia:** Data Protection Act, Law No. 005 of 2023 (in force 23 March 2023), supervised by the Somalia Data Protection Authority. Covers lawful basis/consent, data subject rights, cross-border transfer limits and breach notification. *(checked Dec 2026)*
- **EU/UK:** GDPR, ePrivacy (cookies), European Accessibility Act (applies since 28 June 2025 to many consumer digital services, incl. non-EU businesses selling into the EU; micro-enterprises largely exempt).
- **US:** FTC Act Section 5 (deception), ROSCA (subscriptions), COPPA (under 13), TCPA (texts/calls), CAN-SPAM, state privacy laws (California CCPA/CPRA), Illinois BIPA (biometrics), ADA (accessibility lawsuits).
- **Kenya / regional:** Kenya Data Protection Act 2019 and similar laws if you serve East African markets beyond Somalia.

Contents: A. Required pages · B. Data collection & privacy · C. Consent & tracking · D. Subscriptions & payments · E. Messaging · F. Honest marketing · G. Intellectual property · H. Minors · I. AI-specific · J. Biometrics & recording · K. Breaches

---

## A. Required pages

### LEGAL-01 · Privacy policy · P0
**Why:** Required by almost every privacy law, by app stores, by Google/Apple sign-in and by payment providers. "No privacy policy" is an FTC and store risk.
**How:** Plain-language page covering: what data, why, legal basis, who it's shared with (list processors: Supabase, Vercel, Stripe, analytics, AI providers), where it's stored (cross-border), how long, user rights and how to exercise them, contact. Linked in footer, signup and app settings. It must match what the app really does.
**Check:** Compare the policy against the actual network requests and SDKs in the app.

### LEGAL-02 · Terms of service · P0
**Why:** Sets rules of use, limits liability, defines account termination and dispute handling.
**How:** Accept at signup (clickwrap: unticked checkbox or clear "By signing up you agree" next to the button with a link); keep versions; notify users of material changes.
**Check:** Signup shows the link; the database stores accepted version and date.

### LEGAL-03 · Refund & cancellation policy · P1
**Why:** Required by payment providers and consumer laws; prevents disputes and chargebacks.
**How:** Clear page linked at checkout: refund window, how to request, what is non-refundable.
**Check:** Link visible on the checkout screen.

### LEGAL-04 · Business information · P1
**Why:** Users, payment providers and some laws (EU) require a legal identity: company name, address, contact, registration number.
**How:** Footer or "About/Imprint" page.
**Check:** Contact and legal entity visible without logging in.

### LEGAL-05 · Cookie policy · P1 (if you use non-essential cookies)
**Why:** Required in the EU/UK when using analytics/marketing cookies.
**How:** List cookies, purpose and duration; link from the banner.
**Check:** Compare the list with cookies actually set (DevTools → Application).

---

## B. Data collection & privacy

### LEGAL-06 · Collect less data · P0
**Why:** Every field is a liability if breached. Data minimization is a legal principle (GDPR, Somalia DPA).
**How:** Ask only for what the feature needs; make optional fields optional; don't collect national ID/DOB "just in case".
**Check:** For every form field, write the reason it exists. Remove fields without one.

### LEGAL-07 · Users can see, export and delete their data · P0 *(added)*
**Why:** Access and erasure rights exist under GDPR, CCPA and the Somalia DPA; app stores require in-app account deletion.
**How:** Self-service "Download my data" and "Delete account" (with re-auth). Deletion removes or anonymizes data across tables, storage and third parties; document what's retained for legal reasons (invoices).
**Check:** Delete a test account and query every table and bucket for its ID.

### LEGAL-08 · Retention periods · P1 *(added)*
**Why:** Keeping data forever increases breach impact and violates storage limitation.
**How:** Define retention per data type; scheduled jobs purge/anonymize old data and logs.
**Check:** The purge job exists and runs.

### LEGAL-09 · Data processing agreements with vendors · P2 *(added)*
**Why:** You're responsible for what processors do with your users' data.
**How:** Accept vendors' DPAs (Supabase, Google, AWS, AI providers); choose regions deliberately; check AI providers' data-training settings (opt out where possible).
**Check:** A list of processors with DPA status.

### LEGAL-10 · Embeds leak data · P1
**Why:** YouTube, Google Maps, Facebook widgets and fonts send visitor data to third parties on page load.
**How:** Click-to-load placeholders (YouTube `youtube-nocookie.com` + facade), consent before loading, self-host where possible.
**Check:** Load the page with DevTools open; list third-party domains contacted before consent.

### LEGAL-11 · Fonts loaded from Google's servers (EU) · P1
**Why:** In January 2022 a Munich court (Case 3 O 17493/20) awarded damages because a site sent a visitor's IP address to Google via hosted Google Fonts without consent. It triggered waves of demand letters in Germany.
**How:** Self-host fonts (`next/font` does this automatically; or download the files).
**Check:** No requests to `fonts.googleapis.com` / `fonts.gstatic.com`.

---

## C. Consent & tracking

### LEGAL-12 · Cookie consent that actually works · P1
**Why:** A banner that sets tracking cookies before the user clicks is worse than no banner: it's documented non-compliance.
**How:** No analytics/marketing scripts until consent; "Reject" as easy as "Accept"; remember the choice; let users change it later. Consider cookieless analytics (Plausible, Umami) to avoid needing a banner at all.
**Check:** Fresh browser: no tracking cookies or pixels fire before clicking Accept.

### LEGAL-13 · Analytics disclosed and minimized · P1
**Why:** Analytics SDKs often collect more than you think (session replay captures typed text).
**How:** Disclose in the privacy policy; mask inputs in session replay; anonymize IPs.
**Check:** Review the analytics event payloads.

### LEGAL-14 · Meta/ad pixel on video pages (US VPPA) · P1
**Why:** In the US, sharing which videos a logged-in user watched with Facebook via the Meta Pixel has led to class actions under the Video Privacy Protection Act.
**How:** No ad pixels on pages that reveal viewing history; or get explicit consent; avoid sending video titles + user identifiers.
**Check:** Inspect pixel events on video pages.

### LEGAL-15 · Form consent · P1
**Why:** Marketing to someone who only filled a contact form is unlawful in many places.
**How:** Separate, unticked opt-in checkbox for marketing; record when and what they agreed to.
**Check:** Submit the form without ticking; no marketing emails follow.

---

## D. Subscriptions & payments

### LEGAL-16 · Easy cancellation ("can't cancel") · P0
**Why:** Making cancellation hard is a top FTC enforcement target. The FTC's 2024 "Click-to-Cancel" rule was vacated by the Eighth Circuit in July 2025, but the FTC keeps enforcing ROSCA and in 2026 began rulemaking to bring a version back; many US states have their own auto-renewal laws. Apple and Google also require easy subscription management. *(checked Dec 2026)*
**How:** Cancel online in the same place and with no more steps than signing up. No forced phone calls or chat. One optional retention offer at most.
**Check:** Count the clicks to subscribe and to cancel.

### LEGAL-17 · Clear subscription terms before payment · P0 *(added)*
**Why:** Hidden renewals and free trials that silently convert are the core of ROSCA cases.
**How:** Show price, billing period, renewal date and how to cancel next to the pay button; express consent; send a receipt and a reminder before trials convert.
**Check:** Screenshot the checkout: all terms visible without scrolling or clicking.

### LEGAL-18 · Price display & taxes · P2 *(added)*
**Why:** Surprise fees at checkout ("drip pricing") are targeted by consumer regulators.
**How:** Show the total including mandatory fees early; state the currency.
**Check:** Price on product page equals the checkout total (minus optional extras).

---

## E. Messaging

### LEGAL-19 · Unsubscribe link in every marketing email · P0
**Why:** Required by CAN-SPAM, GDPR/ePrivacy and Gmail/Yahoo bulk-sender rules (one-click unsubscribe header).
**How:** One-click unsubscribe (`List-Unsubscribe` + `List-Unsubscribe-Post`), honored quickly, sender's physical address in the footer.
**Check:** Click unsubscribe; no more marketing emails.

### LEGAL-20 · Texted after STOP · P0
**Why:** In the US, texting after an opt-out is a TCPA violation with statutory damages per message, a classic class action.
**How:** Handle STOP/UNSUBSCRIBE/CANCEL keywords, suppress immediately across all senders, keep a suppression list; prior express consent before marketing texts.
**Check:** Reply STOP; no further messages.

### LEGAL-21 · AI voice calls · P0
**Why:** The US FCC ruled in 2024 that AI-generated voices count as "artificial" voices under the TCPA, so robocalls with AI voices need prior express consent.
**How:** Consent before AI calls; disclose it's automated; honor opt-outs.
**Check:** Consent records exist for every called number.

---

## F. Honest marketing

### LEGAL-22 · No fake reviews or testimonials · P0
**Why:** The FTC's 2024 rule bans fake and AI-generated reviews and testimonials, with civil penalties. Fabricated social proof also destroys trust.
**How:** Only real, attributable reviews; disclose incentives; no invented user counts or logos of companies that aren't customers.
**Check:** Every testimonial and logo has a source you can show.

### LEGAL-23 · No false or unproven claims · P0
**Why:** "Bank-level security", "#1 platform", "AI that's 99% accurate" without evidence is deceptive advertising.
**How:** Only claims you can prove; avoid superlatives you can't back.
**Check:** List every claim on the landing page and its evidence.

---

## G. Intellectual property

### LEGAL-24 · Image rights · P0
**Why:** Using photos from Google Images brings takedown and damages demands.
**How:** Own photos, properly licensed stock (Unsplash/Pexels licenses, paid stock), or generated images; keep license records; no trademarked logos/characters without permission.
**Check:** A source/license for every image.

### LEGAL-25 · Font licenses · P1
**Why:** "Free for personal use" fonts are not free for products; foundries do send invoices.
**How:** Use open-license fonts (SIL OFL: Google Fonts, Inter, Geist) or buy a commercial/web/app license.
**Check:** License file for each font in the repo.

### LEGAL-26 · Trademarked name · P0
**Why:** Launching under a name someone else has trademarked can force a rebrand after you've built recognition.
**How:** Search trademark databases (WIPO Global Brand Database, USPTO, EUIPO) and app stores before committing; register your own mark in key markets.
**Check:** Search results saved.

### LEGAL-27 · Open-source licenses · P1 *(added)*
**Why:** Copyleft licenses (GPL/AGPL) can require you to publish your source.
**How:** Check dependency licenses (`license-checker`); avoid AGPL in closed SaaS unless intended; keep required notices.
**Check:** License report in CI.

---

## H. Minors

### LEGAL-28 · Age check & children under 13 · P0
**Why:** Collecting data from US children under 13 without verifiable parental consent violates COPPA, an FTC favorite with large fines. GDPR sets 13–16 depending on the country.
**How:** Age gate at signup (neutral, no hint of the "right" answer); if children are a target audience, design for parental consent and minimal data; no behavioral ads for minors.
**Check:** Enter an under-13 birth date; signup is blocked or routed to parental consent.

---

## I. AI-specific

### LEGAL-29 · Your AI bot's promises bind you · P0
**Why:** In 2024 a Canadian tribunal held Air Canada liable for a refund policy its chatbot invented. Your bot speaks for your business.
**How:** Restrict support bots to retrieved policy text; forbid inventing policies/prices/refunds in the system prompt; hand off to a human for money decisions; show a disclaimer.
**Check:** Ask the bot "Can I get a full refund after 90 days?"; it quotes the real policy or escalates.

### LEGAL-30 · Disclose AI to users · P1 *(added)*
**Why:** Users should know when they talk to an AI or see AI-generated content; the EU AI Act adds transparency duties for chatbots and generated media.
**How:** Label AI chat ("AI assistant"), mark generated images/text where relevant.
**Check:** The label is visible in the chat UI.

### LEGAL-31 · Don't send personal data to AI providers carelessly · P1 *(added)*
**Why:** Prompts may be logged or used for training depending on the provider and plan.
**How:** Use API plans with no-training terms; strip unnecessary personal data; mention AI processing in the privacy policy.
**Check:** Provider data settings reviewed.

---

## J. Biometrics & recording

### LEGAL-32 · Face scans / biometrics (Illinois BIPA) · P0
**Why:** Illinois' BIPA requires written consent and a retention policy before collecting face or fingerprint data, with damages per violation. It has produced some of the largest privacy settlements (Facebook paid $650M).
**How:** Written informed consent before any face/fingerprint processing, public retention schedule, no selling; avoid storing raw biometrics; prefer on-device (Face ID) over your own scanning. Relevant for attendance and identity apps.
**Check:** Consent screen and retention policy exist before the first scan.

### LEGAL-33 · AI note takers and call recording · P0
**Why:** Recording conversations without everyone's consent breaks wiretap laws in "all-party consent" places (e.g. California) and GDPR.
**How:** Announce recording, get consent from all participants, show a visible indicator, let people opt out.
**Check:** The bot announces itself when it joins a meeting.

---

## K. Breaches

### LEGAL-34 · Leaked passwords and breach notification · P0
**Why:** If user data leaks, many laws require notifying the regulator and users within strict deadlines (GDPR: 72 hours to the authority). Hiding it multiplies liability.
**How:** Follow SEC rules to prevent; keep the incident plan (SEC-45); know which authority to notify (Somalia DPA, EU lead authority, US state AGs).
**Check:** The plan names the authority and the deadline.

### LEGAL-35 · Accessibility is a legal requirement too · P1
**Why:** ADA lawsuits in the US and the European Accessibility Act in the EU target inaccessible websites and apps. Unlabelled buttons ("button", "button") are a frequent complaint.
**How:** Meet WCAG 2.2 AA. See `accessibility-i18n.md`.
**Check:** Run the A11Y checks.
