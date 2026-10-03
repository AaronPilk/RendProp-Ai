# Audit rerun — 2026-10-03

Read-only. Reconciles yesterday's audit (`AUDIT-2026-10-02-CLAUDE.md`) against
Codex's follow-up (`fix/audit-cost-guards-20261002`, draft PR 21) by checking
every disputed claim against the **live** database, the **live** function
catalog, the **live** site, and the actual branches — not against either
document.

Builds 38→43 shipped overnight. **App Store submission recorded at build 42.**

---

## Two things I got wrong yesterday, verified against production

### 1. The "P0 trial farming, $8.52 per reinstall" was wrong. It is $0.20.
I asserted `handle_new_user` grants a 7-day trial on every signup. That was
true when I wrote migration 0010 on Sept 1. Migration
`20261001152146_subscription_confirmed_trial_start` changed it on Oct 1, and I
audited on Oct 2 without re-reading the live trigger body. The live body is:

```sql
insert into public.orgs (name, plan, trial_ends_at, plan_source)
values (…, 'free', null, null)
```

A reinstall mints a **free** org: 1 render, 5 photo edits, 0 reels/aerials/
Topaz, $3.00 ceiling, **$0.20 worst case**. All 32 trial orgs in production
carry a non-null `plan_source` — every one went through Apple subscription
confirmation. Nobody reached the $8.52 trial anonymously.

**Residual, real, small:** anonymous reinstall still farms $0.20 of free AI.
That is a P3 cost nit, not a P0. Codex has additionally moved paid-AI guards to
server-validated identity.

### 2. The `buildPartialBlock` mechanism in the crash doc was wrong for this toolchain.
The sweep agent claimed iOS 16's `ViewBuilder` left-nests siblings pairwise, so
"every sibling adds a layer." I propagated that into the corrected doc. The crash
log's `AppStoreTools: 27A261` is the **iOS 26 SDK**, whose `ViewBuilder` uses
variadic-generic `buildBlock<each Content>` — a **flat** tuple. Sibling count
lengthens the mangled name; it does not deepen recursion. The depth comes from
`ModifiedContent` chains, `_ConditionalContent`, and composition. The
named-struct fix is still correct, for the composition reason. Doc re-corrected.

Also conceded: my `ai-enhance` note said `created→queued` let a read-only member
push a job into the worker's claim set. The claim set already included
`created`, so the transition expanded nothing. The gate gap was real; that
consequence was overstated.

---

## Yesterday's findings — current status, each verified live

| Finding | Status | How verified |
|---|---|---|
| Trial farming P0 | **Withdrawn** (see above). Residual $0.20/reinstall. | live `handle_new_user`, `orgs.plan_source`, `plan_entitlements.free` |
| `ai-enhance` ungated | **Fixed, deployed v35.** Authenticates, then 503 "unavailable". Reads no job, touches no queue. | branch source + live catalog version |
| `toolboxSection` crash | **Fixed in build 40** (`2abce99`). `ListingToolCard` / `ListingToolLinkTile` / `ListingToolButtonTile` / `ListingToolboxGrid` / `ListingToolboxSection` — the named-struct fix exactly. | build-43 branch source |
| `shareSection` 15 siblings | **Fixed.** Now a function with 4 direct children. The 15 was the build-37 branch. | build-43 branch source |
| `HomeDashboardView` launch depth | **Fixed.** Body is now 8 named section structs + 3 inline. | build-43 branch source |
| Monthly meters fail-open | **Fixed.** `durableRateLimit` throws 503 on RPC failure; memory fallback only on an explicit opt-in used by unbilled public routes. | branch source |
| Idempotency optional | **Fixed.** `requiredIdempotencyKey`, 8–128 printable chars, on photo/video/chapters/voice. | branch source |
| Coach per-user only | **Fixed.** Membership resolves before generation; 600-call daily workspace limit added. | Codex report; consistent with branch |
| Upload MIME asymmetry | **Acknowledged, unchanged**, with a transport rationale. No demonstrated bypass. Fine. | — |
| `pg_net` in public | **Unchanged.** Still an advisor WARN. | — |
| Four "anon SECURITY DEFINER" advisor hits | Still false positives, unchanged. | — |

**Deployed catalog matches Codex's list exactly** — all 15 versions cited
(ai-photo 52, ai-video 49, ai-chapters 26, ai-voice 35, coach 22, property 16,
ai-enhance 35, beacon 38, leads 39, events 29, team 19, admin 30, me 46,
apple-subscriptions 22, ai-copy 19) are the live versions. 25 functions total
are ACTIVE.

---

## What Codex found that I missed

**A real TOCTOU on video cost admission.** Two concurrent 4K drone submissions
each project 4,800¢ against 6,000¢ of headroom and both pass the read-only
precheck — 9,600¢ admitted against a 6,000¢ ceiling. (The monthly Topaz meter
independently caps the count, which my "$172 burst" example yesterday ignored —
that figure was overstated.)

Fixed with an immutable priced hold committed before the provider POST, via
`app_video_cost_reserve` / `app_video_cost_settle` under the same
`org_month_spend:` advisory lock as render accounting. Migration
`20261003024724_app_video_cost_reservations` is applied once.

**Verified live:** `reserve` and `settle` are **service-role only**
(anon ✗, authenticated ✗), `SECURITY DEFINER` with an **empty `search_path`**.
Only `app_video_held_cents` — a member-scoped SUM — is callable by authenticated.
That is the correct shape. Every reservation/settle RPC in the schema (upload,
voice, video-erase, spatial) is likewise service-only.

Scope is honest in Codex's own words: this is a hold on **drone/reel/aerial
only**. Photo, voice, chapters and Coach still run on feature meters plus a
two-minute dedupe window. Don't describe it as universal reservation coverage.

---

## Coherence — still holds, and the site moved with the model

- **Site ↔ DB plan numbers agree:** Starter 4/100/6/2, Pro 10/200/12/4,
  Team 25/400/25/8, matching `plan_entitlements` exactly.
- **Trial copy is accurate to the new model:** "Downloading or signing in does
  not activate a trial… requires confirmation of an eligible Apple subscription."
  `llms.txt` says the same. This is what prevents the 10-02 confusion recurring.
- **Pricing invariants:** 7/7 from yesterday still pass. 86% margin at full
  utilisation on every paid tier.

---

## What is actually still open

1. **Device evidence for the crash fix.** Codex says so explicitly; I agree.
   Builds 40–43 need confirmation on a physical arm64e phone with a listing that
   has an asset + photos + aerial. My App Store Connect session expired before I
   could check for post-build-40 crash reports — **someone with a live session
   should look at TestFlight → Crashes.** That is the one thing between "fixed in
   source" and "fixed."
2. **`pg_net` in the public schema.** Low, but it is the only advisor WARN with
   a real remediation that nobody has taken.
3. **Residual $0.20 anonymous farm.** Worth closing eventually; not worth a hard
   wall (see next section).
4. **Invoice reconciliation** for Topaz estimates marked `price_estimated` —
   Codex flags this as outstanding. It is the gap between the ledger and the
   actual fal bill.

---

## My own unmerged branch needs a decision, not a merge

`claude/call-fixes-20260917` at `0071443` (hard Apple sign-in wall + photo-edit
supersession) is now **stale and partly wrong-headed**:

- Its primary justification — trial farming — was built on the stale trigger.
  The real exposure is $0.20/reinstall.
- The live product position, published in `llms.txt`, is **"Everything works
  without an account… Sign in with Apple is optional."** A hard wall contradicts
  the shipped product and its App Store review notes.
- `IdentityGate<Content: View>` is a generic wrapper on the launch path — the
  crash sweep flagged it as making launch depth worse.
- It will conflict with build 40–43's refactor of `FlythroughDetailView` and
  `RendpropApp`.

**Recommendation: do not merge it as-is.** The photo-edit supersession half
(declutter replaces the original; restyle goes back to the pre-staging base) is
still the right product behaviour and is worth re-applying on top of the current
branch as its own small change. The sign-in wall should be dropped unless Aaron
wants it for a product reason independent of cost. It has never been compiled.

---

## Method note

Yesterday's two errors share a cause: asserting from knowledge I had built
myself weeks earlier, instead of re-reading the live artifact. Both were caught
by Codex checking the live system. Every claim in this rerun that could be
checked against production was.
