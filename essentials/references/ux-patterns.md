# UX Laws & Patterns (UX)

How the product behaves and guides people, separate from how it looks. Laws are from Laws of UX (lawsofux.com) and long-standing HCI research.

Contents: A. UX laws · B. Screen states · C. Forms · D. Navigation (incl. mobile tab bars) · E. Copy & feedback · F. Onboarding & monetization

---

## A. UX laws (apply as design checks)

### UX-01 · Jakob's law · P1
**Why:** Users spend most of their time on other products and expect yours to work the same way.
**How:** Use familiar patterns: logo top-left goes home, cart top-right, settings under the avatar, swipe-to-go-back. Innovate on your core value, not on basics.
**Check:** Could a new user find settings, search and logout without thinking?

### UX-02 · Hick's law · P1
**Why:** More choices = slower decisions and more drop-off.
**How:** One primary action per screen; progressive disclosure (advanced options behind "More"); sensible defaults.
**Check:** Count options on key screens (pricing, signup, main menu).

### UX-03 · Fitts's law · P1
**Why:** Small, far targets are slow and error-prone, especially on phones.
**How:** Touch targets ≥ 44×44pt (iOS) / 48dp (Android), at minimum 24×24px (WCAG 2.2); primary actions in the thumb zone (bottom of screen on mobile); spacing between targets.
**Check:** Measure tap targets on mobile.

### UX-04 · Von Restorff (isolation) effect · P2
**Why:** The item that differs is remembered and noticed.
**How:** Make exactly one thing stand out: the recommended plan, the primary CTA. If everything is highlighted, nothing is.
**Check:** Squint at the page: one thing pops.

### UX-05 · Doherty threshold · P1
**Why:** Responses under ~400 ms keep users engaged; slower feels broken.
**How:** Optimistic UI, instant pressed states, skeletons, prefetch on hover.
**Check:** Time from tap to visible feedback < 100 ms; to result < 400 ms where possible.

### UX-06 · Miller's law (chunking) · P2
**Why:** People hold limited information in short-term memory.
**How:** Chunk content: phone numbers grouped, long forms split into steps, menus grouped into 5–9 items.
**Check:** No ungrouped list of 15+ options.

### UX-07 · Goal-gradient effect · P2
**Why:** People speed up as they near a goal.
**How:** Progress bars in multi-step flows, "2 of 3", start progress partly filled (e.g. account created = step 1 done).
**Check:** Multi-step flows show progress.

### UX-08 · Aesthetic-usability effect · P2
**Why:** People perceive attractive designs as easier to use and forgive small issues.
**How:** Polish matters for trust, but it doesn't replace usability testing.
**Check:** Both look and task success tested.

### UX-09 · Peak-end rule · P1
**Why:** People judge an experience by its most intense moment and its end. A dull "Setup complete." with a gray OK button wastes the moment.
**How:** Design the ending: success screen with a clear next step, a small celebration for big milestones (MOT confetti/check), a useful summary.
**Check:** Review the end of signup, checkout, onboarding and submission flows.

### UX-10 · Tesler's law (conservation of complexity) · P2 *(added)*
**Why:** Complexity can't be removed, only moved. Someone has to handle it: the system or the user.
**How:** Push complexity to the system: auto-detect, defaults, smart formatting, pre-filled data.
**Check:** For each form field: could the system infer it?

### UX-11 · Zeigarnik effect · P2 *(added)*
**Why:** People remember unfinished tasks; a visible "profile 70% complete" pulls them back.
**How:** Show incomplete setup tasks as a checklist.
**Check:** New users see what's left to do.

### UX-12 · Serial position effect · P2 *(added)*
**Why:** First and last items are remembered best.
**How:** Put the most important nav items at the ends; key info at start and end of pages.
**Check:** Review nav order.

---

## B. Screen states (every data screen has all of them)

### UX-13 · Loading state · P1
**How:** Skeletons matching the final layout (not a spinner on a blank page); no layout jump when data arrives.

### UX-14 · Empty state with a call to action · P1
**Why:** "No data" is a dead end. The empty state is the first screen new users see.
**How:** Explain what will appear here, why it's useful, and give the action to create the first item ("No invoices yet → Create invoice"). Different copy for "no results for this search" vs "nothing created yet".

### UX-15 · Error state · P0
**How:** Plain-language message saying what happened and what to do, with a retry; keep the user's input. Never raw error codes or stack traces.

### UX-16 · Success state · P1
**How:** Confirm what happened and what's next ("Invoice sent to Amina. View invoice / Send another"). Toasts for small actions, a screen for big ones.

### UX-17 · Partial and offline states · P2 *(added)*
**How:** Show what loaded even if one widget failed; show an offline banner; disable actions that need a connection with an explanation.

---

## C. Forms

### UX-18 · Labels above fields · P1
**Why:** Placeholder-as-label disappears when typing; side labels break on mobile.
**How:** Visible label above each field; placeholder only for an example format.

### UX-19 · Buttons say the action · P1
**Why:** "Submit", "OK" and "Yes" make users read the whole dialog.
**How:** Verb + object: "Create invoice", "Delete 3 files", "Send payment of $40".

### UX-20 · Inline validation at the right time · P1 *(added)*
**Why:** Errors shown while still typing are annoying; errors only after submit are frustrating.
**How:** Validate on blur, re-validate on change after an error; error text next to the field; focus the first error on submit.

### UX-21 · Right keyboard and autofill · P1 *(added)*
**How:** `type="email"`, `inputmode="numeric"`, `autocomplete="email | tel | one-time-code | current-password | new-password | street-address"`. Lets password managers and phones fill forms.

### UX-22 · Password visibility toggle · P2
**How:** Eye button to show password; especially important on mobile.

### UX-23 · Mark optional, not required · P2 *(added)*
**How:** If most fields are required, mark the few optional ones "(optional)".

### UX-24 · Smart input formatting · P2 *(added)*
**How:** Accept phone numbers with spaces or country code, trim whitespace, format as typed without blocking paste.

### UX-25 · Confirm destructive actions, prefer undo · P1
**Why:** Confirmation dialogs get clicked through; undo actually saves people.
**How:** For reversible actions, act immediately with an "Undo" toast (soft delete). For irreversible or costly actions, a confirm modal naming the object ("Delete invoice INV-0042?"), and for severe ones, type the name to confirm.

### UX-26 · Input clears with intention · P2
**How:** Clear (×) button in search fields; clear form after success only when the user expects it.

---

## D. Navigation

### UX-27 · Mobile tab bar basics · P1
**How:** 3–5 top-level destinations; icon + label; current tab clearly selected; tapping the active tab scrolls to top / returns to root.

### UX-28 · Floating pill tab bar · Taste
A floating, rounded tab bar (iOS 26 "Liquid Glass" style). Modern look; keep labels and contrast.

### UX-29 · Search within thumb reach · P2
Put search at the bottom on mobile or make it reachable with one hand.

### UX-30 · Animated tab icons · P2
Icon morphs from outline to filled when selected (see MOT).

### UX-31 · Bar shrinks or hides on scroll · P2
Header or tab bar collapses when scrolling down, returns when scrolling up, giving content more room.

### UX-32 · Collapsing large title · P2
Large title collapses into the nav bar on scroll (iOS pattern).

### UX-33 · Swipe between tabs and swipe back anywhere · P2
Support horizontal swipe for tab content and edge/full-screen swipe back where native users expect it (and not where it conflicts, REL-23).

### UX-34 · Long-press shortcuts · P2
Long-press for quick actions (context menus) as an accelerator, never as the only way.

### UX-35 · Bar becomes a menu / slide-over side menu · P2
For more than 5 sections, a "More" tab or side drawer; on desktop a sidebar.

### UX-36 · Breadcrumbs and clear location in deep apps · P1 *(added)*
In ERPs and admin apps, breadcrumbs and page titles show where the user is.

### UX-37 · Keyboard shortcuts & command palette for power users · P2 *(added)*
⌘K / Ctrl+K command palette and shortcuts for frequent actions in productivity tools (Linear-style). Show them in tooltips.

---

## E. Copy & feedback

### UX-38 · Clear, human microcopy · P1 *(added)*
Short, specific, no jargon. "We couldn't send the invoice because the email is invalid", not "Error 422".

### UX-39 · Pressed states on everything tappable · P1
Visual response within 100 ms: scale down slightly, darken, or highlight.

### UX-40 · Hover states (desktop) · P1
Every clickable element changes on hover; cursor pointer on links/buttons.

### UX-41 · Progress for long tasks · P1
Determinate progress bars for uploads/exports; steps for multi-stage processes.

### UX-42 · Notifications that respect attention · P2 *(added)*
Group, let users control frequency per type, never notify for nothing.

---

## F. Onboarding & monetization

### UX-43 · Onboarding shows value first · P1
Let users do the core action quickly (Duolingo: a lesson before signup). Ask for data only when needed. Skippable tours.

### UX-44 · Paywall sells benefits, not features · P1
"Never lose an invoice again" beats "Unlimited storage". Show what they get, the price clearly, trial terms (LEGAL-17), and an easy way out.

### UX-45 · Way bigger landing CTA · P1
The main landing CTA must be large and obvious (not a 13px link-button); repeated at the end of the page; one CTA message.

### UX-46 · Social proof that is real · P1
Real testimonials, real logos, real numbers (LEGAL-22).
