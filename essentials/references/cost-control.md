# Cost Control (COST)

Usage-based services (AI models, maps, SMS, storage, serverless) bill per call. One loop, one leaked endpoint or one missing limit can cost more in a weekend than the app earns in a year. Every paid call needs a ceiling.

---

### COST-01 · Budget alerts and hard caps on every paid service · P0 *(added, do this first)*
**Why:** Without alerts you find out from the invoice.
**How:** Set budget alerts (50%, 80%, 100%) and hard spending limits where offered: Anthropic/OpenAI usage limits, Google Cloud budgets, Supabase spend cap, Vercel spend management, Twilio limits.
**Check:** Screenshot of each provider's limit settings in the key inventory (SEC-26).

### COST-02 · Using the priciest AI model for everything · P1
**Why:** Large models cost many times more than small ones; most tasks (classification, extraction, short replies) don't need them.
**How:** Route by task: small/fast model by default, large model only for hard reasoning. Set `max_tokens`. Use prompt caching for long repeated system prompts. Batch API for non-urgent jobs.
**Check:** Cost per feature per 1,000 users estimated and logged.

### COST-03 · Map loaded a million times · P1
**Why:** Map APIs charge per load; a map on every list item or on a high-traffic page explodes cost.
**How:** Static map image instead of interactive where possible; load the interactive map only on click; cache geocoding results; restrict the key by referrer (SEC-25); consider OpenStreetMap-based tiles.
**Check:** Count map loads per page view in the provider console.

### COST-04 · Address autocomplete letter by letter · P1
**Why:** Calling a Places API on every keystroke = 20 paid calls per address.
**How:** Debounce (300 ms), minimum 3 characters, session tokens (Google Places bills a session, not each keystroke), cache results.
**Check:** Type an address and count network calls.

### COST-05 · AI agents that "search until 100% sure" · P0
**Why:** Agent loops without a step or budget limit can run for hours.
**How:** Max iterations, max tokens per task, max cost per user per day, timeout; stop when confidence is "good enough" and ask the user.
**Check:** Give the agent an impossible task; it stops within limits.

### COST-06 · Bots talking to bots ("say hi forever") · P0
**Why:** An AI reply triggers another AI reply (two bots, an auto-responder, a webhook echo), forever.
**How:** Never let bot output trigger another bot without a loop guard (sender check, hop counter, rate limit per conversation).
**Check:** Connect two of your bots to each other in staging.

### COST-07 · Endless voice/video/AI sessions · P1
**Why:** Realtime voice and video are billed per minute; a user who forgets to hang up costs hours.
**How:** Idle detection, max session length, auto-disconnect with warning, per-user daily minutes.
**Check:** Leave a session open; it ends on its own.

### COST-08 · Your AI endpoint used by someone else ("your AI, my Discord") · P0
**Why:** An open `/api/chat` route is a free AI proxy; others wire it into their bots and you pay.
**How:** Require auth on AI routes; per-user rate and token quotas; check origin; never expose provider keys to the client.
**Check:** Call the AI endpoint with curl and no session; it must be rejected.

### COST-09 · Other sites hotlinking your images ("your images, my site") · P2
**Why:** You pay bandwidth for someone else's traffic.
**How:** Serve through a CDN with hotlink protection or signed URLs; referrer checks for heavy assets.
**Check:** Embed one of your images on another domain.

### COST-10 · Recursive triggers ("photo resized forever") · P0
**Why:** A function triggered by uploads writes its output into the same folder, triggering itself endlessly.
**How:** Write outputs to a different bucket/folder; check metadata to skip already-processed files; set concurrency and invocation limits.
**Check:** Upload one file and confirm exactly one resize runs.

### COST-11 · Homepage loads every post · P1
**Why:** Fetching the whole table on every visit costs database reads, bandwidth and speed.
**How:** Pagination or infinite scroll with limits; select only needed columns; cache public pages (ISR/CDN).
**Check:** Check query size and response size of the home page with 10,000 rows seeded.

### COST-12 · N+1 queries and missing indexes · P1 *(added)*
**Why:** One page makes hundreds of queries; the database plan has to be upgraded early.
**How:** Eager-load relations, index foreign keys and filter columns, watch slow-query logs.
**Check:** Count queries per request in logs; run `EXPLAIN` on the slowest.

### COST-13 · SMS, email and WhatsApp send limits · P0 *(added)*
**Why:** Messaging is paid per message, and abuse (SEC-36) runs up bills quickly.
**How:** Per-user and global daily caps, queue with rate limits, alert on spikes, prefer email/push for non-critical messages.
**Check:** Trigger 100 sends in a minute; they are capped.

### COST-14 · Logs and analytics volume · P2 *(added)*
**Why:** Debug-level logging in production can cost more than the servers.
**How:** Info level in production, sampling for high-volume events, retention limits.
**Check:** Monthly log volume reviewed.

### COST-15 · Egress and large downloads · P2 *(added)*
**Why:** Cloud providers charge for data leaving; repeated large downloads add up.
**How:** CDN caching with long cache headers for static assets; compress; avoid serving originals when thumbnails do.
**Check:** Review the bandwidth line on the last invoice.

### COST-16 · Idle and forgotten resources · P2 *(added)*
**Why:** Test servers, preview environments and old databases run all month.
**How:** Tag resources by project/owner; monthly review; auto-sleep previews.
**Check:** List all running resources and their owners.

### COST-17 · Cost per user is known · P1 *(added)*
**Why:** If a free user costs more than a paid user pays, growth makes you poorer.
**How:** Track AI tokens, storage and messaging per user/tenant; compare with pricing; enforce plan limits in code.
**Check:** A dashboard or query shows the top 10 users by cost.
