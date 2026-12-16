# Reliability & Edge Cases (REL)

Real users are on bad networks, get phone calls, press Back, tap twice, and come back three days later. Demos never test this. Each rule below is a scenario to test, not just a principle.

Contents: A. Network & API · B. Double actions & payments · C. Navigation & Back · D. State that must survive · E. Interruptions (mobile) · F. Data edge cases

---

## A. Network & API failures

### REL-01 · Wi-Fi dies mid-action · P0
**Why:** A request sent but never answered leaves the user unsure if it worked. They retry and double-pay, or give up.
**How:** Every mutating request has a timeout, a visible pending state, and a recoverable error state ("Couldn't confirm. Checking…"). After reconnect, re-query the server for the real result before offering retry.
**Check:** Start a payment/submit, turn on airplane mode during the request. The UI must not show success or a blank screen, and retrying must not create a duplicate.

### REL-02 · Switching Wi-Fi ↔ mobile data · P1
**Why:** The connection changes mid-session; websockets and long requests drop silently.
**How:** Listen for `online`/`offline` events; reconnect sockets with backoff; refetch stale queries on reconnect (TanStack Query `refetchOnReconnect`).
**Check:** Load a live screen, switch networks, confirm data refreshes without a manual reload.

### REL-03 · Slow network (3G / expensive data) · P1
**Why:** Many users, especially in East Africa, are on slow or costly connections. A 4 MB page is a broken page.
**How:** Show skeletons within 100 ms; lazy-load below the fold; compress images (WebP/AVIF, correct sizes); keep JS bundles small; avoid autoplay video.
**Check:** Chrome DevTools → Network "Slow 4G" and "3G". Main content usable within 5 s; page weight noted.

### REL-04 · API takes 30 seconds · P1
**Why:** Long waits with no feedback feel like a crash; the user refreshes and loses work.
**How:** Show progress after 1 s, a "still working" message after ~8 s, and a cancel option. For jobs longer than ~10 s (AI generation, exports), move them to a background job and notify on completion.
**Check:** Add an artificial 30 s delay in dev; the UI stays responsive and explains what is happening.

### REL-05 · Third-party / AI provider is down · P1
**Why:** Your app breaks because someone else's API did.
**How:** Wrap external calls with timeout + retry with exponential backoff + jitter; circuit-break after repeated failures; show a degraded mode ("AI suggestions unavailable, you can still continue"); have a fallback model/provider for critical AI paths.
**Check:** Point the provider URL at a dead host; the rest of the app keeps working.

### REL-06 · Network blocks your API (hotel / school / corporate Wi-Fi) · P2
**Why:** Some networks block unusual ports, websockets, or non-standard domains.
**How:** Serve the API over 443 on the same or a well-known domain; fall back from websockets to long-polling/SSE.
**Check:** Test on a restrictive network or block the socket port locally.

### REL-07 · An error gives a blank screen · P0
**Why:** A white screen is the worst failure: no message, no way out.
**How:** Error boundaries at route and widget level (`error.tsx` in Next.js App Router); a global fallback with "Try again" and "Go home"; log the error to monitoring.
**Check:** Throw inside a component deliberately; a friendly fallback shows and the error appears in monitoring.

### REL-08 · Image never loads · P2
**Why:** Broken-image icons and collapsing layouts look amateur.
**How:** Fixed aspect-ratio containers, a neutral placeholder/blur, `onError` fallback image, and `alt` text.
**Check:** Block the image CDN; layout does not jump and a placeholder shows.

### REL-09 · Retries done safely · P1 *(added)*
**Why:** Naive retries multiply load during an outage and can double-execute writes.
**How:** Retry only idempotent requests (GET, or writes with an idempotency key); exponential backoff with jitter; cap attempts.
**Check:** Review the fetch wrapper; writes without idempotency keys are not auto-retried.

### REL-10 · Offline mode for core flows · P2 *(added)*
**Why:** Field apps (health campaigns, attendance, sales) are used where signal comes and goes.
**How:** Cache the app shell (service worker/PWA); queue writes locally (IndexedDB) with a visible "pending sync" badge; sync and resolve conflicts on reconnect.
**Check:** Create a record offline, reconnect, confirm it syncs exactly once.

---

## B. Double actions & payments

### REL-11 · Charged twice / pays twice · P0
**Why:** Double-taps, retries and refreshes create duplicate charges. This is the fastest way to lose trust and get chargebacks.
**How:** (1) Disable the button and show a spinner on first tap. (2) Send an **idempotency key** (UUID generated when the checkout screen opens) with the payment request; the server stores keys and returns the first result for repeats. (3) Use the provider's idempotency support (Stripe `Idempotency-Key`). For mobile money (EVC Plus, Zaad, M-Pesa), store a pending transaction with a unique reference before calling the provider and reconcile via callback/status check.
**Check:** Double-click Pay fast; send the same request twice with curl. Exactly one charge in the database and provider dashboard.

### REL-12 · Same request sent twice (any write) · P0
**Why:** Duplicate orders, messages, invoices, votes.
**How:** Same pattern as REL-11 for every create: disable on submit, idempotency key or a unique constraint on a natural key (e.g. `UNIQUE(user_id, election_id)` for votes).
**Check:** Replay the request; the database has one row.

### REL-13 · Message / form sent twice · P1
**Why:** Pressing Enter and clicking Send, or slow feedback, causes repeats.
**How:** Optimistic UI with a client-generated ID; the server dedupes on that ID.
**Check:** Hammer Enter on a slow network; one message appears.

### REL-14 · Payment state machine · P0 *(added)*
**Why:** Payments are not instant. Treating "request sent" as "paid" ships goods for free or charges without delivering.
**How:** Model states explicitly: `created → pending → succeeded | failed | expired | refunded`. Only fulfil on `succeeded` confirmed by a server-side webhook/callback (verify its signature), never by the client redirect alone. Run a reconciliation job for stuck `pending`.
**Check:** Kill the browser after paying; the order still completes via webhook.

---

## C. Navigation & Back button

### REL-15 · Back wipes the form · P0
**Why:** Losing typed data is infuriating; users leave.
**How:** Persist drafts (sessionStorage/localStorage or server draft) on change; restore on return. Warn with `beforeunload` only when there are unsaved changes.
**Check:** Fill half a long form, go Back, come forward: the data is there.

### REL-16 · Back does nothing or exits the app · P1
**Why:** Modals, tabs and in-page steps that don't touch history break the back gesture.
**How:** Multi-step flows and important modals push a history entry (or URL param), so Back closes the modal or goes to the previous step. On Android, handle the hardware back.
**Check:** Open every modal/step and press Back; it returns one step, never exits unexpectedly.

### REL-17 · Back skips several screens · P1
**Why:** Redirect chains (`router.push` + redirects) put junk in history.
**How:** Use `replace` for redirects and post-submit navigation; `push` only for real user navigation.
**Check:** Walk a flow and press Back repeatedly; each step is a screen the user actually chose.

### REL-18 · Back after submit resubmits · P1
**Why:** The "Confirm form resubmission" dialog or a second order.
**How:** Post/Redirect/Get: after a successful POST, `replace` to a result page.
**Check:** Submit, press Back, press Forward: no resubmission.

### REL-19 · Onboarding restarts · P1
**Why:** Users who finished onboarding see it again after refresh or re-login.
**How:** Store onboarding progress on the server (per user), not only in local state.
**Check:** Finish onboarding, clear local storage, log in on another device: it does not repeat.

### REL-20 · Login page shown while logged in · P1
**Why:** Looks broken and confuses users.
**How:** Middleware redirects authenticated users away from `/login` and `/signup` to the app (or the `next` URL).
**Check:** While logged in, visit `/login` directly.

### REL-21 · Deep link kicks the user out · P1
**Why:** A shared link sends logged-out users to login, then dumps them on the home page.
**How:** Preserve the target in a validated `next`/`returnTo` param (same-origin only; see SEC-05) and redirect after login.
**Check:** Logged out, open a deep link, log in: you land on the linked page.

### REL-22 · Opens a deleted page / push to deleted item · P1
**Why:** Notifications, bookmarks and shared links outlive the data.
**How:** Proper 404/410 page with a way back ("This invoice was deleted"), never a crash. Notifications check the target exists before navigating.
**Check:** Delete an item, then open its old link and notification.

### REL-23 · Swipe gestures conflict · P2
**Why:** Swiping a photo carousel triggers the browser/OS back gesture.
**How:** Use `touch-action` and `overscroll-behavior-x: contain` on horizontal scrollers; keep carousels away from screen edges.
**Check:** On iOS Safari and Android, swipe a carousel from near the edge.

### REL-24 · Refresh on any URL works · P1 *(added)*
**Why:** SPAs that only work from the home page break on refresh or shared URLs.
**How:** Every route renders from its URL alone (server routing/fallback configured; state in URL or fetched).
**Check:** Refresh on every route, including nested and filtered ones.

### REL-25 · UI state lives in the URL · P2 *(added)*
**Why:** Filters, tabs, search and pagination that reset on Back or can't be shared.
**How:** Store them in query params (`nuqs` or `useSearchParams`).
**Check:** Filter a table, open an item, press Back: filters remain.

---

## D. State that must survive

### REL-26 · Save is lost · P0
**Why:** The UI says "Saved" but the server rejected it, or the user leaves before it finishes.
**How:** Show "Saved" only after server confirmation; show "Saving…" and "Unsaved changes" states; autosave long content with debounce; surface failures clearly.
**Check:** Make the save endpoint fail; the UI must show the failure and keep the data.

### REL-27 · Upload is killed · P1
**Why:** Switching apps, locking the phone or a network drop cancels large uploads.
**How:** Resumable uploads (tus / Supabase resumable uploads / S3 multipart); show progress; allow retry without re-picking the file.
**Check:** Start a large upload, background the app or drop the network, come back: it resumes or offers retry.

### REL-28 · Session expires mid-task · P1
**Why:** The user writes for 20 minutes, presses Save, and is sent to login, losing everything.
**How:** Refresh tokens silently; if re-login is needed, do it in a modal and retry the pending request after; keep the draft.
**Check:** Expire the token manually, then submit a form.

### REL-29 · Back after 3 days · P2
**Why:** Stale caches, expired sessions, deleted data and new app versions all meet at once.
**How:** Version cached data; refetch on focus; handle expired sessions gracefully; prompt to reload when a new deploy is detected.
**Check:** Set system clock forward / clear token, reopen a stale tab.

### REL-30 · Multiple tabs / devices · P2 *(added)*
**Why:** Logging out in one tab while another keeps writing; two editors overwrite each other.
**How:** Sync auth across tabs (`BroadcastChannel`/storage event); use optimistic concurrency (`updated_at` or a version column, reject stale writes).
**Check:** Edit the same record in two tabs and save both: the second is warned, not silently overwriting.

---

## E. Interruptions (mobile reality)

### REL-31 · Phone call / message lands on the Pay button · P1
**Why:** A notification banner or incoming call shifts focus right when the user taps.
**How:** Critical buttons need a confirm step for irreversible money actions, and must be idempotent (REL-11).
**Check:** Trigger a notification while on the payment screen.

### REL-32 · Biometric / Face ID fails · P1
**Why:** Users get locked out with no fallback.
**How:** Always offer passcode/password fallback; limit retries then fall back.
**Check:** Cancel the biometric prompt; there is another way in.

### REL-33 · Copying a 2FA/OTP code from another app · P1
**Why:** Leaving the app resets the screen or the code field.
**How:** Keep the verification screen state when backgrounded; support autofill (`autocomplete="one-time-code"`); allow paste into multi-box OTP inputs.
**Check:** Switch to messages, copy, come back, paste.

### REL-34 · App switch / iOS kills the app in background · P1
**Why:** The OS frees memory; the user returns to a cold start with lost progress.
**How:** Save navigation state and drafts persistently; restore on launch.
**Check:** Background the app, open many heavy apps (or force-kill), reopen.

### REL-35 · Alarm or call mid-recording · P2
**Why:** Audio/video capture stops when the OS takes the audio session.
**How:** Handle interruption events; save what was recorded; offer resume.
**Check:** Start recording and trigger an alarm.

### REL-36 · Headphones / Bluetooth disconnect · P2
**Why:** Audio suddenly blasts from the speaker.
**How:** Pause playback on output route change.
**Check:** Disconnect headphones during playback.

### REL-37 · Low Power Mode / Data Saver · P2
**Why:** Background refresh and autoplay are blocked; heavy animation drains the battery.
**How:** Don't depend on background tasks for correctness; respect reduced motion; pause non-essential polling.
**Check:** Enable Low Power Mode and use the app.

### REL-38 · Battery dies at 1% · P2
**Why:** Same as REL-34 but with no warning.
**How:** Persist important state continuously, not only on exit.
**Check:** Force-kill without background transition.

### REL-39 · Screen Time / parental limits · P2
**Why:** The app is cut off mid-task.
**How:** Same persistence as REL-34.
**Check:** Covered by REL-34 test.

### REL-40 · Rotate the device · P2
**Why:** Layouts break or the screen resets on rotation.
**How:** Responsive layouts that don't reset state; lock orientation only when there is a real reason.
**Check:** Rotate on every main screen with a half-filled form.

---

## F. Data edge cases

### REL-41 · Long names and long text · P1
**Why:** A 40-character name or a long Somali/German word breaks cards, tables and buttons.
**How:** `min-width: 0` on flex children, `text-overflow: ellipsis` with a tooltip/full view, `overflow-wrap: anywhere` for user content; design with worst-case data.
**Check:** Seed a user named "Abdirahman Mohamed Abdullahi Hassan-Warsame" and a 300-character title.

### REL-42 · Empty, one, many · P1 *(added)*
**Why:** Screens are designed for "a few items" and break at 0, 1, or 10,000.
**How:** Design each list for empty (see UX empty states), single, and huge (pagination/virtualization).
**Check:** Seed 0, 1 and 10,000 rows.

### REL-43 · Special characters & scripts in input · P1 *(added)*
**Why:** Apostrophes (O'Brien), Arabic, emoji and HTML in names break queries or rendering. Script tags in names are a security bug (SEC-12).
**How:** Parameterized queries, output encoding, UTF-8 everywhere (`utf8mb4` in MySQL).
**Check:** Use `O'Brien`, `<script>alert(1)</script>`, `محمد`, and an emoji as a name.

### REL-44 · Time zones & dates · P1 *(added)*
**Why:** Deadlines and reports shift by hours; "today" differs per user.
**How:** Store UTC (`timestamptz`), display in the user's/organization's zone, label the zone on critical times; be careful with date-only fields.
**Check:** Change the browser time zone and compare displayed dates.

### REL-45 · Money & numbers · P0 *(added)*
**Why:** Floating-point errors make 0.1 + 0.2 ≠ 0.3 on invoices.
**How:** Store money as integer minor units or `NUMERIC`; one rounding rule; store currency with every amount.
**Check:** Sum 1,000 line items with decimals; totals match to the cent.

### REL-46 · Concurrent edits & race conditions · P1 *(added)*
**Why:** Two people booking the last seat; stock going negative.
**How:** Database constraints and transactions (`SELECT … FOR UPDATE`, check constraints), not only app-level checks.
**Check:** Fire 20 parallel requests for the last item; only one succeeds.
