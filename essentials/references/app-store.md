# App Store & Play Store Readiness (STORE)

Rejections cost a week each. Most come from the same short list. Guideline numbers refer to Apple's App Review Guidelines; re-check the live guidelines before submitting, as they change every year. *(checked Dec 2026)*

---

### STORE-01 · Crashes on open · P0 (Apple 2.1)
**Why:** Reviewers test on current iOS versions and fresh installs. A crash at launch is an instant rejection.
**How:** Test a clean install (no cached data, no dev env vars) on the oldest and newest supported OS; production API URLs; crash reporting (Sentry/Crashlytics).
**Check:** TestFlight / internal testing build installed fresh on a real device.

### STORE-02 · No demo login for reviewers · P0 (Apple 2.1)
**Why:** If review can't get past login, they reject.
**How:** Provide a working demo account (with sample data) in review notes; if login uses OTP/SMS, give a bypass for that account; explain any hardware or location needs.
**Check:** Log in with the demo credentials from a new device.

### STORE-03 · Just a website in a wrapper · P0 (Apple 4.2 Minimum Functionality)
**Why:** A WebView pointing at your site is rejected as a "repackaged website".
**How:** Add real native value: push notifications, offline mode, camera/scan, widgets, biometrics, native navigation. Otherwise ship a PWA instead of a store app.
**Check:** List features the app does that the website can't.

### STORE-04 · Paying for digital goods with Stripe · P0 (Apple 3.1.1)
**Why:** Digital content, subscriptions and premium features unlocked inside the app generally must use Apple In-App Purchase. Physical goods and real-world services (deliveries, rides, bookings) may use Stripe or mobile money.
**How:** Decide per product: digital → IAP/Google Play Billing (RevenueCat simplifies both); physical/service → external payments. Rules on external purchase links differ by country and changed in some regions (e.g. US, EU) after 2024–2025 rulings; check the current rule for each storefront.
**Check:** Map every paid item to its allowed payment method.

### STORE-05 · Forced sign-up · P1 (Apple 5.1.1)
**Why:** If features don't need an account, forcing registration before use is grounds for rejection and hurts conversion.
**How:** Let users explore first; ask for an account at the moment it's needed (saving, purchasing, syncing).
**Check:** Open the app fresh: can you see value before signing up?

### STORE-06 · "Coming soon" buttons and placeholder content · P0 (Apple 2.1, 2.3)
**Why:** Incomplete features, lorem ipsum and dead buttons signal an unfinished app.
**How:** Hide unfinished features behind flags; no placeholder text; every button works.
**Check:** Tap every button in the app.

### STORE-07 · Location (or any permission) with no reason · P0 (Apple 5.1.1)
**Why:** Permission prompts need a clear purpose string, and you may only ask for what you use.
**How:** Specific purpose strings ("We use your location to show campaigns near you"); ask in context, not at launch; pre-prompt screen explaining why; app still works if denied.
**Check:** Deny every permission; the app degrades gracefully.

### STORE-08 · Can't report or block (user-generated content) · P0 (Apple 1.2)
**Why:** Apps with user content, social features or AI content generation must include filtering, a way to report content with timely responses, the ability to block abusive users, and published contact information.
**How:** Report button on every piece of UGC, block user, moderation queue, content filter, support contact in app.
**Check:** Report a post and block a user in the app.

### STORE-09 · Google login only · P0 (Apple 4.8)
**Why:** If you offer third-party social login (Google, Facebook), Apple requires also offering an equivalent privacy-focused login option, typically Sign in with Apple.
**How:** Add Sign in with Apple, or offer email login alongside social login, as the current guideline permits.
**Check:** Login screen options reviewed against the current 4.8 text.

### STORE-10 · Android devices in iOS screenshots · P1 (Apple 2.3)
**Why:** Metadata must reflect the actual app on the actual platform.
**How:** Screenshots from real iOS builds in correct device frames; no other platform names in metadata.
**Check:** Review all screenshots and the description.

### STORE-11 · In-app account deletion · P0 (Apple 5.1.1(v), Google Play) *(added)*
**Why:** Since June 2022, apps that support account creation must let users initiate account deletion inside the app; Google Play also requires an in-app path and a web link for deletion.
**How:** Settings → Delete account, with re-authentication and clear consequences; real deletion (LEGAL-07). If the user has an Apple subscription, tell them to cancel it. Revoke Sign in with Apple tokens.
**Check:** Delete an account from the app; data is gone.

### STORE-12 · Privacy labels & Data safety form · P0 *(added)*
**Why:** App Store privacy "nutrition labels" and Google Play's Data safety form must match what the app and its SDKs collect; mismatches cause rejection or removal.
**How:** Inventory every SDK's data collection; fill forms honestly; update when adding SDKs; include a privacy manifest for iOS.
**Check:** Compare the forms with LEGAL-01 and the SDK list.

### STORE-13 · Tracking permission (ATT) · P0 (iOS) *(added)*
**Why:** Tracking users across apps/sites without the App Tracking Transparency prompt is rejected.
**How:** Show ATT before any cross-app tracking; respect "Ask App Not to Track".
**Check:** Deny tracking; no IDFA-based SDK calls happen.

### STORE-14 · Google Play testing requirement for new accounts · P1 *(added)*
**Why:** New personal Play developer accounts must run a closed test with a minimum number of testers for a set period before production access.
**How:** Recruit testers early; plan the wait into the launch date; check current numbers in Play Console.
**Check:** Closed test started with enough opted-in testers.

### STORE-15 · Target API level & OS support · P1 *(added)*
**Why:** Google Play rejects updates targeting old Android API levels; Apple requires recent SDKs.
**How:** Keep build tooling current (Expo SDK / Gradle / Xcode).
**Check:** Play Console and App Store Connect show no warnings.

### STORE-16 · Push notification permission timing · P1 *(added)*
**Why:** Asking at first launch gets denied and can't be re-asked easily; using push for ads breaks guidelines.
**How:** Ask after a moment of value ("Get notified when your invoice is paid?"); no marketing push without opt-in.
**Check:** Fresh install: no permission prompt on first screen.

### STORE-17 · Support URL, contact and age rating · P1 *(added)*
**Why:** A missing support URL or a wrong age rating causes rejections.
**How:** Working support page, honest age rating questionnaire.
**Check:** Open the support URL from the store listing.
