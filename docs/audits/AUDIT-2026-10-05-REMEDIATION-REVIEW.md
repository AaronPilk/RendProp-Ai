# Review of Codex's full-system remediation — 2026-10-05

Branch reviewed: `fix/full-system-audit-20261005` @ `27f5412` (150 files,
+5,682/−746 over `f64c842`). Read-only; spot-checked against source with
`git show` and against production with direct reads. Nothing edited but this file.

## Verified in source — the Tier-1 fixes are real

| Finding | Fix present at |
|---|---|
| `photos` direct DML (disclosure bypass) | `20261005215832_photo_authority_acl_contract.sql:4` — `revoke insert,update,delete on table public.photos from public,anon,authenticated`; RPCs `studio_photo_authority`, `studio_attach_photo`, `studio_photo_caption` in `…215724_photo_authority_rpc_expand.sql` |
| Brokerage pricing callable by anon | `20261005215707_brokerage_pricing_service_acl.sql` — revokes 3 functions **(see gap below)** |
| Sandbox grants production plans | `sandbox_testing_required` refusal code in `_shared/http.ts:21`, tested `applejws.test.ts:1090` |
| Global GHL export | No `GHL_LOCATION_ID` / `upsertContact` / `ghl.` reference remains in `leads/index.ts` |
| Partner promo default-on, dead opt-out, invented mortgage estimate | `player.ts:2186` — `partners: isRealEstate(tour) && !hideVendor && prefFlag(…) === true`; no `6.5` / "Estimated from" remains |
| HTTP/www not canonicalised for static pages | `index.ts:24-25` — Worker now runs before the ASSETS binding |

## Verified in production — nothing is live yet (as Codex stated)

- `photos`: `INSERT=t UPDATE=t DELETE=t` for authenticated. **Still open.**
- Five `brokerage_*` functions anon-callable. **Still open.**
- Photo-authority RPCs: **NOT DEPLOYED.**
- Newest applied migration: `20261005202324`. The three fix migrations
  (`215707`, `215724`, `215832`) are not applied.

## One gap in the fix

`20261005215707` revokes `brokerage_price_cents`, `brokerage_price_floor_cents`,
`brokerage_quote`. Production exposes **two more** to anon:

- **`brokerage_cogs_ceiling_cents` — not covered. Add it.** Same class as the
  three (internal pricing input).
- `brokerage_contract(p_org uuid)` — `language sql stable`, SECURITY INVOKER,
  so RLS on the deny-all `brokerage_contracts` table makes it return nothing to
  clients. Safe today; still revoke for hygiene — only `effective_plan` (which is
  SECURITY DEFINER) has any business calling it.

## Pricing gate — arithmetic confirmed, framed for a decision

Codex's table is correct. At a 15% Apple fee and a 75% net-margin target
(`0.25 × net receipts`), the maximum **total** monthly serving cost per tier is:

| | Price | Max serving cost | Current provider ceiling | |
|---|---|---|---|---|
| Starter | $49 | **$10.41** | $12.00 | over |
| Pro | $99 | **$21.04** | $24.00 | over |
| Team | $249 | **$52.91** | $60.00 | over |

What that means in plain terms: the COGS ceilings were set as *safety caps above
worst-case provider spend*, not as margin-preserving limits. An org that drives
spend all the way to the ceiling lands at **~71.5%** net margin, not 75% — and
that's before storage, delivery, voice/chapters, failed attempts, and refunds.
It is not a loss. It is below the stated target by ~3.5 points at the absolute
worst case, and typical usage will sit well under the ceiling.

**Decision for the owner, not for either of us:** either lower the ceilings to
$10 / $21 / $53 (which makes the 75% target enforced at the cap), or accept
~71% as the worst-case floor and keep the headroom for customers. Codex's "the
75% floor is still unenforced" is accurate under the first reading.

The Small Business Program question still matters: Codex notes enrollment is
confirmed but the **effective date** isn't. Until it is, every one of these
numbers could be at 30% instead of 15%, which puts even the ceilings' *typical*
usage under target.

## NO-GO assessment — agreed

Codex declares NO-GO for a broad team launch or App Store submission from this
source. I agree, for exactly the four gates named:

1. **Media revocation.** The renders bucket is public by URL and every shipped
   link lives forever. Codex is right that this "cannot be closed by turning off
   one public domain" — build 44 validates private downloads as SigV4 URLs, Studio's
   import adapter rejects R2 S3 URLs, public pages need an authenticated byte
   boundary with Range/conditional support, and Stream needs its own strategy.
   Disabling the public domain prematurely breaks every current tour.
2. **App Review Sandbox authority.** The fence now refuses Sandbox receipts, which
   means **App Review's own testers will be refused too** unless a bounded,
   pre-funded review account exists. That account doesn't exist yet. This is the
   one that blocks the next submission.
3. **Legal publication.** The drafts are generated; publication still needs
   review of effective date, provider terms, and retention evidence.
4. **Serving-cost allocation.** See above.

## Deployment order — sound, two points to underline

Codex's nine steps are correct. Two carry real risk if done out of order:

- **Photo RPC *expand* → deploy Studio adapter bundle → photo ACL *contract*.**
  Studio currently writes `photos` directly. Revoke first and Studio's photo
  actions 403 until the adapter ships. The three-step order exists for that
  reason; keep it.
- **Do not bulk `supabase db push`.** The ledger has ≥12 files recorded under
  live-timestamp aliases and some historical rows lack digests. The new
  `tools/deploy/check-migration-ledger.mjs` is read-only and "never approves SQL
  writes" — it tells you what's drifted, it doesn't fix it. Apply the three fix
  migrations individually, by name, after confirming their aliases.

## Conceded

Codex is right that my Tier-5 line on video double-charging "omitted its
existing permanent SQL idempotency tombstone." The agent's report did say video
was protected by `unique(org_id, idempotency_key)`; my summary collapsed that
into the photo/voice/chapters case. The 120-second re-charge applies to those
three routes only.

## Still open after this branch (Codex's own list, confirmed)

Fair-housing semantic/multilingual bypasses (#10), hosted per-member listing
selection (#13), opt-in/unsubscribe (#15 — promotional email is *disabled*, not
compliant), Studio industry copy (#31), native industry labels (#32), marketing
logo/OG (#36), terminology (#38), disabled-button styling (#39), Apple web
secret rotation (#28), data export, security.txt, full coordinate minimisation,
Turnstile hostname/action.

## Status line

Source: remediated for Tier 1–3 with regression evidence (1,521 backend tests,
442 Studio tests, 103 migrations replayed, 269/270 invariants). Production:
**unchanged** — every live finding from this morning's audit is still live.
Internal release: 1.0.4 (44). Public: 1.0.3 (42). Neither contains these fixes.
