# Security (SEC)

Most breaches of small apps are not clever hacks. They are default settings never switched on, an API that trusts the client, or a key committed to GitHub. Do these before launch.

Contents: A. Authentication · B. Access control · C. Input & output · D. Secrets & keys · E. Files & storage · F. Abuse & fraud · G. Infrastructure & supply chain · H. Monitoring

---

## A. Authentication

### SEC-01 · Confirm emails · P0
**Why:** Without verification, anyone can sign up as someone else and spam from your app.
**How:** Require email confirmation before sensitive actions (Supabase Auth: "Confirm email" on).
**Check:** Sign up with a fake address; you can't use protected features.

### SEC-02 · Block leaked passwords · P1
**Why:** Users reuse passwords already in breach lists.
**How:** Check against Have I Been Pwned (k-anonymity API). Supabase Auth has "Leaked password protection".
**Check:** Try to register with `Password123!`.

### SEC-03 · Minimum password length · P0
**Why:** Short passwords are cracked in minutes.
**How:** Minimum 8 characters, better 12+; allow long passphrases (no low max length); don't force odd composition rules (NIST 800-63B).
**Check:** Try a 6-character password.

### SEC-04 · Hash passwords properly · P0 *(added)*
**Why:** A leaked database with weak hashes = every account compromised.
**How:** Argon2id or bcrypt (cost ≥ 12). Never MD5/SHA-1/plain SHA-256. Better: use a managed auth provider.
**Check:** Inspect the users table: hashes start with `$argon2id$` or `$2b$`.

### SEC-05 · Safe redirects · P0
**Why:** `?next=https://evil.com` turns your login page into a phishing tool.
**How:** Only allow relative paths or an allowlist of your domains for redirect params; configure allowed redirect URLs in your auth provider.
**Check:** Log in with `?next=https://example.org`; you must land inside your app.

### SEC-06 · Auto log out & session hygiene · P1
**Why:** Shared computers (labs, offices) leave sessions open.
**How:** Idle timeout for sensitive apps (finance/admin), absolute session lifetime, "Log out of all devices", rotate session on login and privilege change. Cookies: `HttpOnly`, `Secure`, `SameSite=Lax` or `Strict`.
**Check:** Inspect cookies in DevTools; leave the app idle past the limit.

### SEC-07 · Brute-force protection on login · P0 *(added)*
**Why:** Bots try thousands of passwords per account.
**How:** Rate-limit by IP and by account; progressive delays; lock or require CAPTCHA after repeated failures; same error for "wrong email" and "wrong password".
**Check:** Script 50 failed logins; you get throttled.

### SEC-08 · 2FA for admins · P1 *(added)*
**Why:** One phished admin password = the whole system.
**How:** Require TOTP/passkeys for admin and finance roles; offer to everyone.
**Check:** Admin login asks for a second factor.

### SEC-09 · Password reset done safely · P0 *(added)*
**Why:** Weak reset flows are the easiest account takeover.
**How:** Single-use, short-lived (≤ 1 h) random tokens; invalidate sessions after reset; don't reveal whether an email exists.
**Check:** Use a reset link twice; the second fails.

---

## B. Access control

### SEC-10 · Everyone is an admin (missing authorization) · P0
**Why:** AI-built apps often check "is logged in" but never "is allowed". Any user can call admin endpoints.
**How:** Role/permission checks on the **server** for every endpoint (NestJS Guards + decorators); deny by default; the UI hiding a button is not security.
**Check:** Log in as a normal user and call an admin API with curl. Must return 403.

### SEC-11 · Row-level security / IDOR · P0 *(added)*
**Why:** Changing `/invoices/123` to `/invoices/124` shows another customer's data. This is the most common real-world bug.
**How:** Every query is scoped to the user/tenant on the server. In Supabase: **RLS enabled on every table** with policies; never expose the `service_role` key to the client. For multi-tenant apps, `tenant_id` on every row and enforced in every query.
**Check:** As user A, request user B's resource IDs. Supabase: run the security advisor; list tables with RLS off.

### SEC-12 · Script in name (XSS) · P0
**Why:** A name like `<img src=x onerror=…>` runs code in every admin's browser that views it.
**How:** Never render user content as HTML (`dangerouslySetInnerHTML`, `v-html`) without sanitizing (DOMPurify); framework escaping on by default; add a Content-Security-Policy.
**Check:** Set your name to `<img src=x onerror=alert(1)>` and view it everywhere it appears, including admin pages, emails and PDFs.

### SEC-13 · Mass assignment · P0 *(added)*
**Why:** Sending `{"role":"admin"}` in a profile update makes you admin.
**How:** Whitelist DTO fields (NestJS `ValidationPipe({ whitelist: true, forbidNonWhitelisted: true })`); never spread request bodies into DB updates.
**Check:** Add `role`, `is_verified`, `balance` to an update request.

### SEC-14 · Own the logins (account ownership) · P1
**Why:** Domains, cloud, app-store and payment accounts registered under a freelancer's or ex-employee's email can be lost or held hostage.
**How:** All critical accounts owned by a company email/group; shared via a password manager (Bitwarden); at least two admins; 2FA on all.
**Check:** List every vendor account and its owner email.

### SEC-15 · Remove access when people leave · P1
**Why:** Former staff keep GitHub, server, database and admin access.
**How:** An offboarding checklist; SSO where possible; rotate shared secrets after departures.
**Check:** Review collaborators on GitHub, the server, Supabase, the domain registrar.

### SEC-16 · Audit log for sensitive actions · P1 *(added)*
**Why:** Without a record you can't investigate fraud, mistakes or disputes ("who deleted this invoice?").
**How:** Append-only log of who did what, when, from where, with before/after for money, permissions and deletions.
**Check:** Delete a record as admin; the log shows it.

---

## C. Input & output

### SEC-17 · Validate on the server · P0 *(added)*
**Why:** Client validation is skipped by anyone with DevTools.
**How:** Schema validation on every endpoint (class-validator / Zod); type, length, range and format.
**Check:** Send invalid data straight to the API.

### SEC-18 · SQL / NoSQL injection · P0 *(added)*
**Why:** String-built queries let attackers read or delete the database.
**How:** Parameterized queries / ORM only; never interpolate input into raw SQL.
**Check:** Search the code for raw query strings with `${`.

### SEC-19 · Security headers · P1 *(added)*
**Why:** Cheap protection against clickjacking, XSS and sniffing.
**How:** `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `frame-ancestors` (in CSP). Use `helmet` in NestJS.
**Check:** Scan with securityheaders.com.

### SEC-20 · CORS configured tightly · P1 *(added)*
**Why:** `Access-Control-Allow-Origin: *` with credentials exposes your API to any site.
**How:** Allowlist your origins.
**Check:** Inspect response headers from a foreign origin.

### SEC-21 · CSRF protection · P1 *(added)*
**Why:** Cookie-based auth lets other sites trigger actions as your user.
**How:** `SameSite` cookies plus CSRF tokens or origin checks for state-changing requests.
**Check:** Submit a cross-site form to a mutating endpoint.

### SEC-22 · SSRF on URL inputs · P1 *(added)*
**Why:** "Import from URL" features can be pointed at your internal network or cloud metadata.
**How:** Allowlist schemes/hosts; block private IP ranges after DNS resolution.
**Check:** Submit `http://169.254.169.254/` and `http://localhost`.

### SEC-23 · Error messages don't leak internals · P1 *(added)*
**Why:** Stack traces reveal paths, versions and queries.
**How:** Generic messages to users, details to logs only; production mode on.
**Check:** Trigger a server error; no stack trace in the response.

---

## D. Secrets & keys

### SEC-24 · Secret scanning · P0
**Why:** Keys committed to Git are found by bots within minutes.
**How:** `.env` in `.gitignore`; GitHub secret scanning + push protection on; `gitleaks` in pre-commit/CI. If a key ever leaked: rotate it, removing it from history is not enough.
**Check:** Run `gitleaks detect` on the repo history.

### SEC-25 · Limit API keys · P0
**Why:** A leaked unrestricted key can run up huge bills or read everything.
**How:** Scope each key to the minimum permissions; restrict by domain/IP/app (Google Maps keys by HTTP referrer); set quotas; separate keys per environment.
**Check:** Review every key in every provider console.

### SEC-26 · List every key · P1
**Why:** You can't rotate what you don't know exists.
**How:** An inventory: key, provider, scope, where used, owner, last rotated. Store in the password manager.
**Check:** The inventory exists and matches the env files.

### SEC-27 · No secrets in the frontend · P0 *(added)*
**Why:** Anything in the browser bundle is public. `NEXT_PUBLIC_*` variables ship to every visitor.
**How:** Only publishable keys in the client; call paid/secret APIs from the server.
**Check:** Search the built JS bundle for `sk_`, `service_role`, API keys.

### SEC-28 · Passwords and tokens in logs · P0
**Why:** Logs are copied to many tools and people; they become a second, unprotected database.
**How:** Redact `password`, `token`, `authorization`, card and ID fields in loggers (pino `redact`); never log full request bodies on auth routes.
**Check:** Log in, then grep logs for the password you used.

---

## E. Files & storage

### SEC-29 · Private buckets · P0
**Why:** Public buckets expose IDs, invoices and medical files to anyone who guesses the URL.
**How:** Buckets private by default; serve files via short-lived signed URLs; storage policies tied to ownership.
**Check:** Open a file URL while logged out.

### SEC-30 · Cap upload size and type · P0
**Why:** Huge uploads fill disks and bills; disguised files run scripts.
**How:** Max size server-side; validate type by content (magic bytes), not extension; strip EXIF location from photos; rename files; serve user uploads from a separate domain or with `Content-Disposition: attachment`.
**Check:** Upload a 2 GB file and an `.html` renamed to `.jpg`.

### SEC-31 · Malware scanning for shared files · P2 *(added)*
**Why:** Platforms that share files between users can distribute malware.
**How:** Scan uploads (ClamAV or a provider) before making them available to others.
**Check:** Upload the EICAR test file.

---

## F. Abuse & fraud

### SEC-32 · Signup CAPTCHA / bot protection · P1
**Why:** Bots create fake accounts to spam, scrape or abuse free tiers.
**How:** Invisible challenge (Cloudflare Turnstile, hCaptcha) on signup, login after failures, contact forms and password reset.
**Check:** Submit the form via script without a token.

### SEC-33 · Rate limiting on all public endpoints · P0 *(added)*
**Why:** Without limits, one script can exhaust your API, your SMS budget or your AI credits.
**How:** Per-IP and per-user limits (`@nestjs/throttler`, Redis-backed in production; edge limits at Cloudflare). Stricter on auth, OTP, AI and email-sending routes.
**Check:** Script 1,000 requests to the OTP endpoint.

### SEC-34 · Signup spike alerts · P2
**Why:** A sudden wave of signups is usually an attack or abuse, not growth.
**How:** Alert when signups/OTP sends exceed a baseline.
**Check:** The alert exists and was tested.

### SEC-35 · Fraud checks on payments · P1
**Why:** Stolen cards and fake orders cause chargebacks and account bans by the payment provider.
**How:** Enable the provider's fraud tools (Stripe Radar), require 3-D Secure where available, flag velocity (many attempts per card/IP).
**Check:** Provider fraud settings reviewed.

### SEC-36 · OTP/SMS pumping protection · P0 *(added)*
**Why:** Attackers trigger SMS to premium numbers and you pay the bill.
**How:** Rate-limit per number/IP, block unused country codes, CAPTCHA before sending, alert on spend.
**Check:** Try sending OTPs to many numbers quickly.

---

## G. Infrastructure & supply chain

### SEC-37 · Protect the main branch · P1
**Why:** A bad or malicious push goes straight to production.
**How:** Branch protection: PRs required, CI must pass, no force-push.
**Check:** Try to push directly to `main`.

### SEC-38 · Package alerts · P1
**Why:** Known-vulnerable dependencies are a common entry point.
**How:** Dependabot/Renovate on; `npm audit` in CI; review before merging updates.
**Check:** Dependabot alerts page is enabled and clean of criticals.

### SEC-39 · Made-up packages (slopsquatting) · P0
**Why:** AI coding tools sometimes invent package names that don't exist. Attackers register those names with malware, so installing a suggested package can run malicious code.
**How:** Before installing any package an AI suggested, confirm it exists, is the one you meant, and is maintained (npm page, weekly downloads, repo, age). Commit lockfiles; use `npm ci` in CI.
**Check:** Review every new dependency in a PR diff of `package.json`.

### SEC-40 · Registrar lock & DNS security · P1
**Why:** A hijacked domain redirects all your users and email.
**How:** Registrar (transfer) lock on; 2FA on the registrar account; DNSSEC if supported; renewal auto-pay with a reminder.
**Check:** WHOIS shows `clientTransferProhibited`.

### SEC-41 · HTTPS everywhere · P0 *(added)*
**Why:** Plain HTTP leaks sessions on public Wi-Fi.
**How:** TLS on all domains, HTTP→HTTPS redirect, HSTS.
**Check:** Visit `http://` versions of all domains.

### SEC-42 · Server hardening · P1 *(added)*
**Why:** VPSs exposed with default settings get brute-forced within hours.
**How:** SSH keys only, no root login, firewall (only 80/443 and SSH), fail2ban, automatic security updates, database not exposed to the internet.
**Check:** `nmap` your server from outside; only expected ports are open.

### SEC-43 · Webhook signature verification · P0 *(added)*
**Why:** Anyone can POST a fake "payment succeeded" to an open webhook URL.
**How:** Verify the provider's signature and timestamp; reject replays.
**Check:** Send an unsigned request to the webhook.

---

## H. Monitoring

### SEC-44 · Security events are logged and alerted · P1 *(added)*
**Why:** You find out about breaches from users or the news instead of your own system.
**How:** Log failed logins, permission denials, admin actions, key usage spikes; alert on anomalies.
**Check:** Generate 20 failed logins; an alert or dashboard entry appears.

### SEC-45 · Incident plan · P2 *(added)*
**Why:** Panic during a breach makes it worse.
**How:** A one-page plan: who to call, how to rotate keys, how to take the app offline, who notifies users/regulator (Somalia DPA, GDPR 72-hour rule if applicable).
**Check:** The plan exists and someone other than you has read it.
