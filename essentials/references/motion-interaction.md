# Motion & Interaction (MOT)

Motion should explain what changed, confirm actions, and guide attention. AI tools won't add these unless you **name** them, so this file is also a vocabulary: use the names in prompts.

Contents: A. Motion rules (always apply) · B. Micro-interactions · C. Page & state transitions · D. Scroll effects · E. Signature / hero effects

---

## A. Motion rules

### MOT-01 · Respect reduced motion · P0
**Why:** Motion triggers nausea for people with vestibular disorders; it's a WCAG requirement for non-essential animation.
**How:** `@media (prefers-reduced-motion: reduce)` → replace movement with fades or nothing; Framer Motion `useReducedMotion`.
**Check:** Turn on Reduce Motion in OS settings; big movements stop.

### MOT-02 · Short durations · P1
**Why:** Slow animations make the app feel sluggish.
**How:** Micro-interactions 100–200 ms; small UI transitions 200–300 ms; large/page 300–500 ms. Exits faster than entrances.
**Check:** Review duration tokens.

### MOT-03 · Natural easing / springs · P1
**Why:** Linear motion looks mechanical.
**How:** Ease-out for entering, ease-in for leaving, springs for interactive drag/press (Framer Motion `type: "spring"`).
**Check:** No `linear` except for spinners/progress.

### MOT-04 · Animate transform and opacity only · P1
**Why:** Animating width, height, top or left forces layout and drops frames on cheap phones.
**How:** Use `transform` and `opacity`; `will-change` sparingly; FLIP/`layout` animations for size changes.
**Check:** DevTools Performance: no layout thrash during animations.

### MOT-05 · Motion has a purpose · P1
**Why:** Decoration-only motion everywhere is distracting and slows tasks.
**How:** Each animation answers: what changed, where did it go, did my action work? Skip motion on high-frequency actions in work tools (ERP data entry).
**Check:** For each animation, name its purpose.

### MOT-06 · Never block input with animation · P1 *(added)*
**How:** Users can act while animations run; interruptible animations.

---

## B. Micro-interactions

| ID | Name | What it is | Use when |
|---|---|---|---|
| MOT-07 | **Pressed state** | Button scales to ~0.97 and darkens on press | Every tappable element (P1) |
| MOT-08 | **Success check** | Checkmark draws itself (SVG `stroke-dashoffset`) after an action succeeds | Saves, submissions, payments |
| MOT-09 | **Checkbox check** | The tick draws itself when checked | Task lists, settings, consent |
| MOT-10 | **Error state shake** | Field/button shakes horizontally ~3 times on invalid input | Wrong password, invalid code (pair with text, never shake alone) |
| MOT-11 | **Like button** | Heart scales up with a small burst of particles | Likes, favorites, saves |
| MOT-12 | **Confetti burst** | Short particle explosion | Big milestones only: first sale, course completed (peak-end, UX-09) |
| MOT-13 | **Number pop-in / ticker** | Digits roll or scale in when a value changes | Counters, balances, dashboards |
| MOT-14 | **Text state swap** | Button text cross-fades "Save" → "Saving…" → "Saved" | Async buttons |
| MOT-15 | **Icon swap** | Icon morphs or rotates into another (copy → check, play → pause, menu → close) | Toggles, copy buttons |
| MOT-16 | **Blur swap** | Old content blurs and fades out while new content un-blurs in | Swapping text/values, tab content |
| MOT-17 | **Gooey plus reveal** | Plus button stretches like liquid into a menu of actions | Floating action buttons |
| MOT-18 | **Input clear with dissolve** | Text dissolves (fade + blur/particles) when the clear button is pressed | Search fields |
| MOT-19 | **Avatar group hover** | Overlapping avatars spread apart on hover, showing names | Team lists, collaborators |
| MOT-20 | **Card stack hover** | Stacked cards fan out on hover | Showing multiple items/plans compactly |
| MOT-21 | **Learn more hover** | Arrow slides right / underline grows on hover | Text links and secondary CTAs |
| MOT-22 | **3D tilt** | Card tilts toward the cursor (perspective transform) | Feature cards, product shots (desktop only) |
| MOT-23 | **Copy button feedback** | Icon swaps to check + "Copied" tooltip for 2 s | Every copy button |
| MOT-24 | **Toast open/close** | Toasts slide/scale in, stack, swipe to dismiss (Sonner) | Feedback for small actions |
| MOT-25 | **Dropdown menu morph** | Menu grows from its trigger (origin-aware scale) instead of popping | Menus, popovers |
| MOT-26 | **Animated tab icons** | Outline icon fills/bounces when selected | Mobile tab bars |

## C. Page & state transitions

| ID | Name | What it is | Use when |
|---|---|---|---|
| MOT-27 | **Skeleton loader and reveal** | Gray placeholders shimmer, then real content fades in place | Every data-loading screen (P1) |
| MOT-28 | **Shimmer text** | Light sweep across text ("Thinking…", "Generating…") | AI waiting states |
| MOT-29 | **Organic shimmer** | Softer, irregular shimmer (noise-based) for premium loading | AI products, hero placeholders |
| MOT-30 | **Text reveal** | Words or lines fade/slide up one after another | Headlines, AI streaming output |
| MOT-31 | **Shared element / View Transitions** *(added)* | A thumbnail grows into the detail page | List → detail navigation (View Transitions API, Framer Motion `layoutId`) |
| MOT-32 | **List add/remove animation** *(added)* | Items slide in, others move smoothly to make room | Todo lists, carts (`AnimatePresence`, auto-animate) |
| MOT-33 | **Stagger** *(added)* | Children animate in with small delays (30–50 ms) | Lists and grids appearing |
| MOT-34 | **Card to full screen** | A card expands into a full-screen view | Detail views, galleries |

## D. Scroll effects (landing pages)

Use one or two per page, not all. Always test on mobile and with reduced motion.

| ID | Name | What it is |
|---|---|---|
| MOT-35 | **3D phone that turns** | A device mockup rotates as you scroll, showing different screens |
| MOT-36 | **Stacked screenshots** | Screenshots stack on top of each other as you scroll (sticky cards) |
| MOT-37 | **Line-by-line copy** | Text reveals one line at a time, or words light up as you scroll |
| MOT-38 | **Headline that stays put** | Sticky headline while content scrolls beside/behind it |
| MOT-39 | **Features that fan out** | Cards start stacked and spread into a grid |
| MOT-40 | **Sliding app name** | Huge brand text moves horizontally with scroll (marquee tied to scroll) |
| MOT-41 | **Two-speed background (parallax)** | Background moves slower than foreground |
| MOT-42 | **Slider that sharpens** | Image goes from blurred to sharp as it enters view |
| MOT-43 | **Demo that plays** | Product video/animation plays when it enters the viewport, pauses when it leaves |
| MOT-44 | **Progress indicator** *(added)* | Thin bar showing reading progress for long pages |

**How:** CSS scroll-driven animations (`animation-timeline: view()`), or GSAP ScrollTrigger / Framer Motion `useScroll`. Lazy-load heavy media.

## E. Signature / hero effects

Memorable once, tiring if overused. Pick at most one per site, matched to the brand. Heavy effects (WebGL, particles) need a static fallback for low-power devices and reduced motion.

| ID | Name | What it is |
|---|---|---|
| MOT-45 | **Exploded view** | A product splits into its layers/parts on scroll |
| MOT-46 | **Before/after hero** | Draggable divider comparing two images |
| MOT-47 | **Liquid distortion** | Image ripples/distorts under the cursor (WebGL shader) |
| MOT-48 | **Venom button** | Button with a liquid, tendril-like hover effect |
| MOT-49 | **Spiral gallery** | Images arranged in a 3D spiral that rotates with scroll |
| MOT-50 | **Particle portrait** | An image made of particles that scatter and reform with the cursor |
| MOT-51 | **Image accordion** | Image strips expand on hover to show the full image |
| MOT-52 | **ASCII animation** | Image or video rendered as animated text characters |
| MOT-53 | **3D parallax** | Layers at different depths move with the cursor or device tilt |
| MOT-54 | **Dither explosion** | A dithered (dotted) image bursts/disperses around a focal element |

Note: dithering and ASCII also appear on AI-slop lists (VIS-58). As one deliberate hero moment they're a style; as background filler they're a cliché.
