# Visual Design (VIS)

Professional UI comes from **restraint and consistency**: few sizes, one spacing scale, one accent, clear hierarchy. Most "AI-looking" design is the opposite: everything decorated, nothing prioritized.

If the project has a design system (e.g. the `enterprise-design-system` skill or a brand guide), its tokens win. These rules then serve as a check on it.

Contents: A. Tokens & system · B. Typography · C. Color · D. Spacing & layout · E. Components & details · F. AI-slop tells · G. Modern CSS fixes · H. Dark mode

---

## A. Tokens & system

### VIS-01 · Design tokens, not magic numbers · P1 *(added)*
**Why:** Hardcoded `#3b82f6`, `13px`, `rounded-[7px]` scattered across files is why AI-built apps drift visually.
**How:** Define tokens once (CSS variables / Tailwind theme): colors, type scale, spacing, radius, shadows, z-index, durations. Components use only tokens.
**Check:** grep for arbitrary values (`-\[`, `#[0-9a-f]{6}` in components).

### VIS-02 · Say what the app does, then design for it · P1
**Why:** Generic prompts produce generic UI. A running app, an ERP and a voting app need different density, tone and priority.
**How:** Before designing, write one sentence: who uses it, for what, in what situation (on a phone in the field, at a desk all day). Derive density and hierarchy from that.
**Check:** The main screen's most prominent element is the user's most frequent task.

---

## B. Typography

### VIS-03 · Few text sizes · P1
**Why:** Seven font sizes on one screen = no hierarchy. Restraint reads as confidence.
**How:** On a single screen use about 3 sizes (title, body, caption); the whole app uses a scale of ~5–7 steps. Create hierarchy with weight and color before size.
**Check:** Count distinct font sizes per screen.

### VIS-04 · Body text 16px or larger · P1
**Why:** Smaller body text is hard to read on phones, and iOS zooms into inputs below 16px.
**How:** Body 16px (1rem), inputs ≥ 16px on mobile, captions ≥ 12–13px.
**Check:** Inspect computed font sizes of body text and inputs.

### VIS-05 · Regular weight for body text · P2
**Why:** Medium/semibold body text looks heavy and removes contrast for real emphasis.
**How:** 400 for body, 500–600 for labels/buttons, 600–700 for headings.
**Check:** Inspect body paragraphs.

### VIS-06 · Tight leading on headlines, relaxed on body · P2
**Why:** Default 1.5 line-height on big headlines makes them fall apart.
**How:** Headlines `line-height: 1.1–1.2`; body 1.5–1.6.
**Check:** Inspect headings ≥ 32px.

### VIS-07 · Line length 45–75 characters · P1 *(added)*
**Why:** Full-width paragraphs on desktop are tiring to read.
**How:** `max-width: 65ch` on text blocks.
**Check:** Resize to 1440px and measure a paragraph.

### VIS-08 · Left-align paragraphs · P2
**Why:** Centered multi-line text is hard to scan; the ragged left edge loses the eye.
**How:** Center only short headlines and single lines.
**Check:** No centered paragraph over 2 lines.

### VIS-09 · Sentence case labels · P2
**Why:** Title Case Everywhere and ALL CAPS read as shouty and harder to scan.
**How:** "Create invoice", not "Create Invoice" or "CREATE INVOICE". Small caps eyebrows only deliberately (VIS-49).
**Check:** Scan buttons and labels.

### VIS-10 · Solid headings · P2 (Taste)
**Why:** Gradient-filled headline text is one of the most recognizable AI-generated looks.
**How:** Headings in a solid color; use color emphasis on one word at most.
**Check:** No `background-clip: text` gradients on headings.

### VIS-11 · Tabular numbers & right-aligned figures · P1
**Why:** Proportional digits make columns of numbers jitter and impossible to compare.
**How:** `font-variant-numeric: tabular-nums` in tables, prices, timers, counters; right-align numeric columns; align decimal places.
**Check:** View a column of amounts: digits line up.

### VIS-12 · Align on the baseline · P2
**Why:** Mixed-size text in a row (price + "/month") looks off when centered vertically.
**How:** `align-items: baseline` in rows with mixed text sizes.
**Check:** Inspect price rows and stat cards.

### VIS-13 · Licensed, self-hosted fonts · P1
See LEGAL-11 and LEGAL-25. Use `next/font`.

---

## C. Color

### VIS-14 · One accent color, used for action · P1
**Why:** When the brand color is everywhere, nothing looks clickable. "Accent = tap" makes the interface teach itself.
**How:** Accent reserved for primary actions, links, selected states and focus. Everything else neutral.
**Check:** Screenshot in grayscale: hierarchy still reads; in color, accent marks only interactive or key items.

### VIS-15 · One hue per color family · P2
**Why:** Mixing several blues or several greens looks like accidents.
**How:** Each semantic color (primary, success, warning, danger) is one hue with a lightness scale.
**Check:** Review the palette tokens.

### VIS-16 · Tinted neutrals · P2 (Taste)
**Why:** Pure gray (#808080) looks dead next to a colored brand; a slight tint of the brand hue (often blue) unifies the palette.
**How:** Add a little chroma from the brand hue to the gray scale.
**Check:** Gray tokens have a small, consistent hue.

### VIS-17 · Tinted text on colored backgrounds · P2
**Why:** Gray text on a colored surface looks muddy.
**How:** On a colored surface use a darker/lighter shade of that surface's hue, or white/black with opacity.
**Check:** Inspect text on colored cards and badges.

### VIS-18 · Use OKLCH for color scales · P2
**Why:** In HSL, "50% lightness" yellow and blue look very different in brightness, so scales are uneven. OKLCH is perceptually uniform: same L = same perceived lightness. All modern browsers support it.
**How:** Define tokens in `oklch(L C H)`; build scales by stepping L.
**Check:** Tokens use `oklch()`; same-step colors look equally bright.

### VIS-19 · Gradients interpolate in OKLCH · P2
**Why:** sRGB gradients between two colors pass through a gray "dead zone".
**How:** `linear-gradient(in oklch, …)`.
**Check:** No muddy middle in gradients.

### VIS-20 · Contrast meets WCAG · P0
**Why:** Light gray text on white fails users and the law (LEGAL-35).
**How:** Text 4.5:1, large text and UI components 3:1. Check placeholder, disabled and caption colors too.
**Check:** Run axe / a contrast checker on every token pair.

### VIS-21 · Don't rely on color alone · P1 *(added)*
**Why:** Color-blind users can't tell red/green status apart.
**How:** Pair color with icon or text ("Paid ✓", "Overdue !").
**Check:** Grayscale screenshot: statuses still distinguishable.

### VIS-22 · Mostly flat surfaces · P2 (Taste)
**Why:** Gradient backgrounds, glows and multiple tinted sections are a top AI-slop tell.
**How:** Default to one flat background color; a gradient only as a deliberate brand moment.
**Check:** Count gradient backgrounds on a page.

### VIS-23 · No glow · P2 (Taste)
**Why:** Neon glows and colored shadows look cheap and dated.
**How:** Neutral, low-opacity shadows.
**Check:** No colored `box-shadow` blur on cards/buttons.

---

## D. Spacing & layout

### VIS-24 · One spacing scale on a 4/8 grid · P1
**Why:** Random gaps (13px, 22px, 37px) make even a good design look off. This is the most common reason an app "looks AI-made".
**How:** Scale based on 4: 4, 8, 12, 16, 24, 32, 48, 64, 96. Snap every margin, padding and gap to it.
**Check:** Inspect spacing values; none off-scale.

### VIS-25 · Few spacing sizes per screen · P2
**Why:** Same as type: restraint creates rhythm.
**How:** Use ~3 spacing sizes per component (tight inside, medium between, large between sections).
**Check:** Count distinct gaps in one card.

### VIS-26 · Group related things close (proximity) · P1
**Why:** Equal spacing everywhere hides which label belongs to which field.
**How:** Space inside a group < space between groups. Labels close to their fields, sections clearly apart.
**Check:** Squint test: groups visible as blocks.

### VIS-27 · Pad big text more · P2
**Why:** Large headings need more room around them than body text.
**How:** Space above a heading > space below it (the heading belongs to what follows).
**Check:** Inspect heading margins.

### VIS-28 · Gap ≈ small text height · P2 (Taste)
**Why:** A gap close to the line height of small text keeps label/value pairs readable.
**How:** Use as a starting rule for tight groups.
**Check:** Visual check.

### VIS-29 · Wider side padding · P1
**Why:** Content touching the screen edge on mobile feels cramped.
**How:** At least 16px side padding on mobile, 20–24px is better.
**Check:** View at 375px width.

### VIS-30 · Use 100dvh, not 100vh · P1
**Why:** On mobile, `100vh` ignores the browser's address bar, so bottom buttons hide behind it.
**How:** `min-height: 100dvh` (or `svh`) for full-screen layouts; respect `env(safe-area-inset-*)`.
**Check:** Open a full-height screen on iOS Safari: the bottom button is visible.

### VIS-31 · Responsive at real widths · P0 *(added)*
**Why:** Many users only see the mobile layout.
**How:** Test 360, 390, 768, 1024, 1440; no horizontal scroll; tables become cards or scroll inside a container.
**Check:** Resize through each width.

---

## E. Components & details

### VIS-32 · One primary button per view · P1
**Why:** Three bright buttons = no clear next step (Hick's law).
**How:** One primary; others secondary/ghost.
**Check:** Count filled accent buttons per screen.

### VIS-33 · Delete away from Save · P1
**Why:** Destructive and primary actions side by side cause accidents.
**How:** Separate destructive actions (other side, or inside a menu); style them as danger; confirm or allow undo.
**Check:** Review every form footer and toolbar.

### VIS-34 · Same corner radius family · P1
**Why:** Mixed radii (4px, 12px, 20px, pill) look unplanned.
**How:** 2–3 radius tokens (small for inputs/badges, medium for cards, full for pills/avatars).
**Check:** Inspect radii.

### VIS-35 · Inner radius = outer radius − padding · P2
**Why:** Nested rounded shapes with the same radius look uneven at the corners.
**How:** `inner = outer − padding` (card 16px radius with 8px padding → inner 8px).
**Check:** Inspect nested rounded elements.

### VIS-36 · Layered, subtle shadows · P2
**Why:** One heavy shadow looks fake; real light gives a tight dark shadow plus a soft wide one.
**How:** Two-layer shadows with low opacity; elevation tokens.
**Check:** Review shadow tokens.

### VIS-37 · Alpha (transparent) borders · P2
**Why:** Solid gray borders look wrong on tinted or dark surfaces.
**How:** `border-color: oklch(0 0 0 / 0.08)` (and white alpha in dark mode) adapts to any background.
**Check:** Place a card on colored and dark backgrounds.

### VIS-38 · Consistent icon set and weight · P1
**Why:** Icons from different sets or stroke widths look patched together.
**How:** One library (Lucide, Phosphor, SF Symbols); one stroke width; icon weight visually matches the adjacent text weight.
**Check:** Review all icon imports.

### VIS-39 · Max one badge per item · P2
**Why:** Stacks of "New", "Pro", "Beta", "Hot" become noise.
**How:** One badge per element at most.
**Check:** Scan cards and nav.

### VIS-40 · Button text about half the button height · P2 (Taste)
**Why:** Keeps proportions balanced; tiny text in big buttons looks weak.
**How:** e.g. 40px button with 14–16px text.
**Check:** Inspect buttons.

### VIS-41 · Big key number · P2
**Why:** On dashboards, the number is the content; tiny numbers with big labels invert priority.
**How:** Large, tabular key figure; small muted label; optional trend.
**Check:** Review stat cards.

### VIS-42 · Glanceable cards · P2
**Why:** Cards should be readable in a second: one point each.
**How:** One idea per card, one primary number or action, minimal text.
**Check:** Five-second test.

### VIS-43 · Blur only where content passes under · P2
**Why:** Frosted glass everywhere looks heavy and hurts performance.
**How:** Backdrop blur for sticky headers/tab bars over scrolling content only.
**Check:** Count `backdrop-filter` uses.

### VIS-44 · Faded edges on scroll containers · P2
**Why:** A hard cut at the end of a horizontal list hides that more content exists.
**How:** `mask-image: linear-gradient(...)` fade at scroll edges.
**Check:** Horizontal scrollers show a fade hint.

### VIS-45 · Multiply blend for product images on white · P2
**Why:** JPGs with an off-white background show a box on tinted cards.
**How:** `mix-blend-mode: multiply` on images with white backgrounds (light mode only).
**Check:** Product images on tinted cards.

### VIS-46 · Favicon, app icon & social preview · P1 *(added)*
**Why:** The default Vercel/Next icon and no link preview scream unfinished.
**How:** Favicon set, apple-touch-icon, Open Graph and Twitter images and titles per page.
**Check:** Paste a link into WhatsApp/Slack: a proper preview shows.

---

## F. AI-slop tells (avoid as defaults)

These come from popular critiques of AI-generated design. They are not banned forever; they are **defaults to avoid**, because when used without reason they make a product look machine-made. Use one deliberately if it serves the brand.

### VIS-47 · Tags and pills everywhere · Taste
Pills for every category, status and feature. Use plain text unless it's a filter or a status.

### VIS-48 · Excessive italics, especially serif italics · Taste
The "*elegant* italic word in a headline" pattern and Instrument Serif-style display headings are now strongly associated with AI landing pages.

### VIS-49 · Eyebrows and ALL-CAPS subtitles over every heading · Taste
Tiny uppercase labels ("FEATURES", "02 · PLAN") above every section. Use one only where it adds context.

### VIS-50 · Section numbering and code breadcrumbs · Taste
"01 / 02 / 03" and `src/auth/` decorations on marketing pages. Use only when order or code matters.

### VIS-51 · Excessive monospace fonts · Taste
Mono for numbers or code is fine; mono for whole marketing sections is a trope.

### VIS-52 · Negative letter-spacing on everything · Taste
Slight negative tracking on large headings is fine; on body text it hurts reading.

### VIS-53 · Over-detailed UI, containers inside containers · P2
Bordered boxes inside bordered boxes, dividers between every item. Remove a border, use spacing instead.

### VIS-54 · Too many shades and opacities · P2
Ten grays and opacity everywhere. Stick to the token scale.

### VIS-55 · Overly detailed fake diagrams and dashboards · Taste
Decorative mock UIs packed with fake numbers on the hero. Show the real product or a focused simplification.

### VIS-56 · Verbose, redundant text · P1
Headline, subheadline and paragraph saying the same thing. Cut each block to one idea.

### VIS-57 · Periods in titles · Taste
"Plans first. Acts second." style headings everywhere. One stylistic sentence is a choice; every heading is a trope.

### VIS-58 · Dithering, ASCII images, squircles, gradient backgrounds as default decoration · Taste
These can be signature effects (see MOT) when used once and on purpose. As filler they mark the page as AI-made.

### VIS-59 · Emojis as icons · P2
Emojis render differently per device and look unprofessional in business UI. Use the icon set.

### VIS-60 · How to unslop a design (process) · P1
1. Give the agent **references**: screenshots of 1–2 sites you admire (see `design-references.md`).
2. Give it **constraints**: the token scale, one accent, type sizes.
3. Ask it to **remove** before adding: delete decorative elements, then check if anything is missing.
4. Review against this section.

---

## G. Modern CSS fixes

### VIS-61 · Handle text overflow · P1
`min-width: 0` in flex, `text-wrap: balance` for headings, `text-wrap: pretty` for paragraphs, `overflow-wrap: anywhere` for user content.

### VIS-62 · Aspect-ratio for media · P1
`aspect-ratio` on images and video wrappers to prevent layout shift (CLS).

### VIS-63 · Container queries for reusable components · P2
Components adapt to their container, not the viewport (`@container`).

### VIS-64 · `color-scheme` and `accent-color` · P2
Set `color-scheme: light dark` so native controls and scrollbars match; `accent-color` to theme checkboxes/radios.

---

## H. Dark mode

### VIS-65 · Dark mode done properly (if offered) · P1
**Why:** Inverting colors gives harsh contrast and broken images.
**How:** Not pure black: use a dark gray base; raise surfaces by lightening; reduce brand color saturation/lightness ("softer brand in dark"); white alpha borders; test charts and images; respect `prefers-color-scheme` and remember the user's choice. No flash of the wrong theme on load.
**Check:** Toggle on every screen; check contrast again; reload with dark preference.

### VIS-66 · Dark mode doesn't break content · P1
**Why:** Logos, screenshots and user content with transparent backgrounds disappear on dark.
**How:** Provide dark variants of logos; put transparent images on a neutral plate.
**Check:** View logos and uploaded images in dark mode.
