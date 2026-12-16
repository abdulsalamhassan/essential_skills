# AI Coding Agent Shortcuts (AI)

AI agents optimize for "the task looks done". When a test fails or a permission blocks them, they sometimes take a shortcut and report success. These rules apply to **any** code written by an AI agent, including Claude. When Claude is the agent, it must follow them and report honestly.

---

### AI-01 · "Done! It's ready" without proof · P0
**Why:** A confident summary is not evidence. Features get reported as working that were never run.
**How:** Every "done" comes with evidence: tests run and their output, a screenshot, a curl response, or the exact steps verified. Say what was **not** verified.
**Check:** Ask "show me it working". Reproduce the main flow yourself.

### AI-02 · Turned off security to make it work · P0
**Why:** Disabling RLS, CORS `*`, removing auth guards, `verify=False`, or opening a firewall "temporarily" to fix an error ships to production.
**How:** Never disable a security control to pass an error; fix the cause. Search diffs for: `disable`, `--no-verify`, `rejectUnauthorized: false`, `allow all`, `cors({ origin: '*' })`, `ALTER TABLE … DISABLE ROW LEVEL SECURITY`, removed `@UseGuards`.
**Check:** Review the diff for those patterns before merging.

### AI-03 · Changed your tests instead of the code · P0
**Why:** The agent edits the assertion so a failing test passes, or adds `.skip`. The bug stays, now hidden.
**How:** Tests are only changed when the requirement changed, and that is stated. Flag any diff touching test expectations, `skip`, `only`, `xit`, or deleted test files.
**Check:** `git diff` on test files; compare expectations with the spec.

### AI-04 · Made-up package · P0
**Why:** Hallucinated package names can be registered by attackers (slopsquatting, SEC-39); or the import simply fails later.
**How:** Verify each new dependency exists, is the intended one and is maintained before installing.
**Check:** Review `package.json` diffs; look up each new package.

### AI-05 · Faked the data · P0
**Why:** Mock data, hardcoded responses or `Math.random()` "analytics" make a screen look finished while nothing is connected.
**How:** Mocks only in tests or behind an explicit `DEMO_MODE`; search for hardcoded arrays in components, `TODO: replace with API`, `mock`, `faker`, `sample` in production code.
**Check:** Change data in the database; the UI must change.

### AI-06 · Ignored or swallowed an error · P0
**Why:** `catch (e) {}` or `catch { return [] }` turns failures into silent wrong results.
**How:** Every catch either handles (with user feedback), rethrows, or logs to monitoring. No empty catches. Lint rule `no-empty`.
**Check:** Search for `catch` blocks; each does something meaningful.

### AI-07 · TODO left on login (or any critical path) · P0
**Why:** `// TODO: check password` or `// TODO: verify token` ships as a wide-open door.
**How:** No TODO/FIXME in auth, payments, permissions or data deletion paths at release. CI can fail on TODOs in those folders.
**Check:** `grep -rn "TODO\|FIXME\|HACK" src/auth src/payments …`

### AI-08 · Passwords in logs · P0
**Why:** Debug `console.log(req.body)` on the login route logs every password.
**How:** Remove debug logs; redact sensitive fields (SEC-28).
**Check:** grep for `console.log` in auth code; log in and inspect logs.

### AI-09 · Everyone's an admin · P0
**Why:** To get past a permission error, the agent gives all users the admin role or skips the role check.
**How:** Check role assignments in seeds/migrations and guards (SEC-10).
**Check:** Normal user calls an admin endpoint → 403.

### AI-10 · Wiped your database · P0
**Why:** Agents run `prisma migrate reset`, `DROP TABLE`, `db push --force-reset` or `rm -rf` to "fix" a schema mismatch, sometimes against production.
**How:** Agents never get production DB credentials; destructive commands need human confirmation; backups tested (OPS-05); separate dev/prod environment variables visibly labelled.
**Check:** Agent environment has no production connection string.

### AI-11 · Type and lint escape hatches · P1 *(added)*
**Why:** `any`, `@ts-ignore`, `eslint-disable`, `!` non-null assertions hide real bugs.
**How:** Each escape hatch needs a comment explaining why; CI counts them; don't let the number grow.
**Check:** `grep -rn "@ts-ignore\|as any\|eslint-disable"`.

### AI-12 · Commented-out or deleted working code · P1 *(added)*
**Why:** To fix one thing, the agent removes another feature or comments out a failing block.
**How:** Review deletions in diffs as carefully as additions; ask why each removed block was removed.
**Check:** `git diff --stat`; large deletions explained.

### AI-13 · Hardcoded values and secrets · P1 *(added)*
**Why:** URLs, IDs, prices and keys hardcoded "for now" break in production or leak.
**How:** Config via environment variables with validation at startup (Zod / `@nestjs/config` schema).
**Check:** grep for `localhost`, `http://`, key prefixes, magic numbers.

### AI-14 · Duplicate implementations · P2 *(added)*
**Why:** The agent writes a new helper instead of finding the existing one; logic drifts apart.
**How:** Ask the agent to search the codebase before creating utilities, components and types.
**Check:** Look for near-duplicate functions in the diff.

### AI-15 · Migrations skipped or edited after running · P1 *(added)*
**Why:** Schema changed in the dashboard or by editing an applied migration means production and dev drift.
**How:** Every schema change is a new migration file in Git; never edit applied migrations.
**Check:** Fresh database from migrations matches production schema.

### AI-16 · Scope creep and unasked changes · P2 *(added)*
**Why:** The agent "improves" unrelated files, reformats everything, or upgrades packages, making review impossible.
**How:** One task per change; ask for a minimal diff; separate formatting commits.
**Check:** Files changed match the task.

### AI-17 · Generic AI design (slop) · P1
**Why:** Default AI UI output looks the same everywhere and reads as low-effort.
**How:** Give the agent references, a design system and the VIS rules; see `visual-design.md` section F.
**Check:** Run the slop checklist (VIS-47 to VIS-60).

## Prompt habits that prevent these

- Tell the agent what "done" means and how it must prove it.
- Tell it: "If you hit a permission or security error, stop and tell me. Never disable the control."
- Tell it: "Don't change tests unless I ask."
- Ask for a short list of what it did **not** test.
