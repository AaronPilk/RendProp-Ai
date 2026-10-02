# Full debugging audit — 2026-10-02

Read-only. Nothing in the tree was edited except this file and the two
corrections to `docs/handoff/CRASH-1.0.3-37-TOOLBOX-TYPE-METADATA-20261001.md`,
because Codex is working the repo live.

Scope: iOS crash-class sweep · all 23 edge functions · live endpoint probe ·
Supabase advisors · pricing/entitlement coherence.

---

## P0 — Trial farming is live, and the prize just grew 13x

Two independent changes combined into a live, unbounded cost exposure. Neither is
wrong on its own.

1. The **trial allowance was widened** since it was set: it now includes
   **1 Topaz ($3.60) and 2 AI aerials ($1.60)** — the two most expensive units in
   the product.
   Max provider COGS per trial is now **$8.52**, against a **$12.00** ceiling.
   It was **$0.64** when the ceiling model was built.
2. The **anonymous launch bootstrap is still shipping.** `signInAnonymouslyIfNeeded()`
   has 2 live call sites on `fix/listing-first-tour-20261001`. It mints a real
   `auth.users` row at launch, and `handle_new_user` grants that row an org with
   `trial_ends_at` set.

**Net:** delete-and-reinstall produces a fresh org, a fresh 7-day trial, and a
fresh $12 ceiling — **as many times as anyone cares to repeat it**, with no
identity, no card, and no rate limit. At $8.52 a pass that is ~$850 per 100
reinstalls, trivially scripted.

The fix already exists and is unmerged: `claude/call-fixes-20260917` commit
`0071443` removes both bootstrap call sites and gates the app on `isIdentified`
(a real Apple identity, which survives reinstall). **It has never been compiled.**
Either merge and build it, or cut the trial's Topaz/aerial allowance to zero
until it lands. Doing neither leaves the hole open at the new, larger size.

---

## P1 — `ai-enhance` is the one billable route with no gate, no quota, no entitlement

`services/supabase/functions/ai-enhance/index.ts`

Every other write/billable function has a role gate (`uploads:93`, `ai-photo:120`,
`ai-video:369`). This one has membership-only auth at `:63-76` and **no
`role === "marketing"` check** — the role that is supposed to be read-only.

- `:109` — `if (job.status === "created") patch.status = "queued"`, and the Python
  worker claims `status in (created, queued)` (`services/worker/db.py:316`). A
  read-only member can push someone else's job into the worker's claim set.
- `:78-87` — the only cost control checks **already-recorded** spend, not queued
  spend, against a **hardcoded** map (`_shared/ledger.ts:87-91`). It is the only
  AI endpoint that never reads `plan_entitlements`, and the only one with **no
  `durableRateLimit` at all** — no burst key, no monthly meter.
- `:92-111` — read-modify-write on a jsonb array with no fence and no length cap.
  Two concurrent POSTs lose one; a retry duplicates one.

**Currently latent:** nothing consumes `_requests` yet (documented at
`docs/handoff/G-worker.md:134`), so no provider money moves. That stops being
true the moment task #25 wires the consumer. Gate it or delete the route now,
while it is still free to do so.

---

## P1 — The crash class is systemic, not one view

Full sweep in `docs/handoff/CRASH-1.0.3-37-TOOLBOX-TYPE-METADATA-20261001.md`
(now corrected). **110 of 480 view properties sit at or above the depth that
crashed.** Depth alone is survivable; depth nested under a deep body is not.

| Rank | Depth | Site | Severity |
|---|---|---|---|
| 1 | 73 | `FlythroughDetailView.body:342` | **known crash host** |
| 2 | 61 | `CaptureView.body:53` | TAP-1 |
| 3 | 57 | `HomeListingsView.body:37` | TAP-1, tab 1 |
| 6 | 49 | `HomeDashboardView.body` (`RendpropApp.swift:2787`) | **LAUNCH** |
| 9 | 45 | `SettingsView.body:114` — 15-child `Form`, 18-modifier chain | TAP-1, tab 3 |

Two things that will cause a wasted fix if missed:

- **`shareSection` (:536) has 15 siblings** vs `toolboxSection`'s 7, in the same
  body, instantiated earlier. Fixing only `toolboxSection` moves the crash.
- **The ten-child `ViewBuilder` limit no longer binds.** iOS 16's
  `buildPartialBlock` left-nests pairwise, so every sibling adds a layer and
  15-child builders compile fine. The guardrail comment at
  `FlythroughDetailView.swift:4843` steers by a rule that no longer exists.

Note for the launch path: `IdentityGate<Content: View>` in the unmerged commit
`0071443` is a **generic wrapper around the entire app**, which spells the whole
inner type into the mangled name. If that commit lands, make its body `AnyView`.
Flagging my own code — this would make the launch path worse, not better.

---

## P2

- **Monthly meters degrade to fail-open.** `_shared/ratelimit.ts:38-48` falls back
  to `memoryRateLimit`, a per-isolate `Map` that resets on cold start. Fine for
  5-minute burst keys; for the 30-day keys (`aiphotomo`, `reelmo`, `aerialmo`,
  `dronemo`, `aivoicemo`) the real allowance during a `bump_rate` outage becomes
  *N isolates × cap/4*, re-granted on every cold start. The hard backstop is
  `log_job_cost()`'s per-org ceiling in Postgres — the monthly meter is a soft
  meter, not a budget. Worth stating so nobody mistakes one for the other.
- **Idempotency is optional on every billable route** (`ai-photo:156`,
  `ai-video:403`, `ai-chapters:339`, `ai-voice:344`). Omit the header, or send
  129+ chars, and dedupe is silently skipped with no 400. `ai-video`'s burst is
  12 per 5 min shared across kinds — at Topaz 4K60 that is ~$172 in one window.
  `uploads:523-532` already validates key shape correctly; lift that validator.
- **`coach` meters per user, not per org**, with no entitlement ceiling
  (`coach/index.ts:271`). Bounded by `MAX_TOKENS=600`, but exposure scales with
  seats — a 400-seat brokerage is 24,000 LLM calls/day with nothing org-scoped.
- **`uploads` content-type asymmetry** (`uploads:478-483`): exact-matched only
  when `content_type_declared = true`. The multipart path (`:451`) matches
  unconditionally. Allowlist still bounds it; the two paths just disagree.

---

## Verified healthy — do not "fix" these

- **All 23 edge functions pass `deno check`.** (A bare `deno check` fails for all
  23 on an npm type-resolution config issue; CI synthesizes `nodeModulesDir` at
  `ci.yml:164`. Not drift.)
- **Live probe, all 23 endpoints:** 20× 401, `leads` 403 (Turnstile),
  `portfolio` 405 (GET-only), `beacon` 400. No unauthenticated 200s.
- **Charge ordering is correct everywhere** — validate → resolve → charge →
  submit, on all four `ai-video` routes and `ai-photo`. The `{}`-body quota burn
  is closed.
- **Cost classes do not share a meter** — `reelmo`/`aerialmo`/`dronemo` are
  distinct keys.
- **Cap 0 → 402, cap > 0 → 429**; degraded entitlement lookup → 503, never 402.
- **`X-Org-Id` honoured at all 22 `orgForUser` call sites.**
- **`/complete` one-shot and `/abort`-after-complete blocked in SQL**, not just
  TS (`0037:309-315`, `RP409`). No path treats a missing ETag as success.
- **No secrets or PII in any `console.*`** across all functions.
- **Pricing coherence holds:** 7/7 checks pass. Site and DB agree (100/200/400
  photo edits). Every paid plan has a ceiling above its worst-case COGS. Margin
  at full utilisation is 86% across all paid tiers. No org sits on an unknown plan.

### Four security-advisor findings that are false positives
`is_admin()` and `is_org_member()` are anon-executable but resolve `auth.uid()`,
which is `null` for anon — they return `false`. `notification_on_lead_insert()`
returns `trigger` and `rls_auto_enable()` returns `event_trigger`; Postgres
refuses to invoke either outside its trigger context and PostgREST will not
expose them. The EXECUTE grants are real, the exploits are not. **Don't spend a
day on these.**

The 42 "RLS enabled, no policy" INFO findings are the intended design — deny-all
by default, with writes going through `SECURITY DEFINER` RPCs.

---

## Real remaining items, in order

1. Close the trial-farming hole — merge+build `0071443`, or zero the trial's
   Topaz/aerial allowance today.
2. Gate or delete `ai-enhance` before task #25 wires its consumer.
3. Fix `toolboxSection` **and** `shareSection` with named structs; then
   `HomeDashboardView` (launch path).
4. Make idempotency mandatory on `/drone`.
5. `pg_net` lives in the `public` schema (advisor WARN) — move it.
