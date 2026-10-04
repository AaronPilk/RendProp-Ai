# Parallel debugging audit — 2026-10-04

Read-only. Four agents in parallel over `origin/fix/beta-feedback-20261004`
(newest; contains the Measurements feature), plus direct production queries
against Supabase `ymgqpbnjpztwjsyvceld`. Nothing in the tree was edited except
this file. Every claim is tagged **VERIFIED** (code or production read) or
**INFERRED** (runtime effect followed from code, not reproduced on a device).

Codex's 10-04 beta report was treated as a map of where fresh bugs live, not as
the audit.

---

## P0 — live now

### 1. Reels have been dead for 27 days, not since Oct 2 — and the health check can't see it

**VERIFIED in production** (`provider_health`, read 2026-10-04):

```
model: bytedance/seedance/v1/pro/fast/image-to-video
consecutive_failures: 28
last_ok_at:  2026-09-07 18:42 UTC
last_fail_at: 2026-10-02 20:44 UTC
last_error_class: upstream
p95_latency_ms: 630
```

Zero successful Seedance calls since September 7. 630 ms p95 is a fast
rejection at submit, not a timeout. Codex's "18 reel 502s on Oct 2" were the
ones a tester happened to notice.

**Most likely cause, INFERRED-strong:** fal is refusing at the account level —
its 403 `"User is locked. Reason: Exhausted balance"` or a 401 on a rotated key.
Both map to our `upstream` class (`_shared/providers/common.ts:77`), fal's
status page shows no incident in the window, and nothing else in the stack
failed. **The owner health probe says "FAL is configured" because it only lists
models (`admin/probe.ts:315-342`)** — a valid key on a locked account passes
that check. Codex's beta row 8 ("FAL should be active … No activity was a ledger
lookback") is consistent with an account that has not produced a billable job
in a month.

**Definitive check, 30 seconds, owner-only:** fal dashboard → Billing. Balance
and lock history around 2026-09-07 and 2026-10-02.

**What it costs testers today (VERIFIED code):** `cost-reservation.ts:95-98` is
`catch { throw new VideoDispatchUnconfirmed(); }` — every fal error, including a
bad photo or a locked account, becomes the same fixed 502 with the cause thrown
away. The route skips the refund for that error (`ai-video/index.ts:1411`), so
**each failed attempt burns one reel from the monthly allowance**. Build 43 then
shows "The video service is unavailable. Try again later." — wrong advice if the
cause is a balance.

**Not yet realized but armed:** the hold taken before the POST has no release
path (migration `20261003020955`, lines 1-3) and no month filter in the held
total (`:59-70`), and it counts toward `org_month_spend_cents`. Phantom holds
today: **0** (VERIFIED) — because no reel attempt has hit the reservation code
since it deployed Oct 3. The first tester who retries 10 times will book
$2.40 of permanent holds against their ceiling. A real fal *rejection* (status
returned, no job created) is not "unconfirmed" and should release; only
timeouts and no-job-id replies are. That needs a release RPC the journal
doesn't have.

### 2. Measurements: every room save rewrites the whole listing from the phone's stale copy

**VERIFIED code path** (`FloorMeasurementsView.swift`, `LiveAPIClient.swift`,
`listings/index.ts`):

Saving a room, deleting one, toggling units, or ending a drag calls `persist`
(FMV:86/90/130/261) → `model.modify` (FMV:233) → `api.updateListing(snapshot)`
(APP:575-581). That update is the **full row**: `sqft` (or JSON null if the
phone's copy is 0 — API:1821-1827), price/beds/baths/address, `status` every
time (API:1864), `sold_at` or null (API:1865), and the entire `details` bag
(API:1846-1851). The server applies it blind — no version, no `updated_at`
precondition (LSTS:213-219). The reply is discarded (APP:752).

The phone only re-reads on launch, foreground, sign-in, pull-to-refresh or
workspace switch. An appraiser measuring on site is in the stale window the
whole time.

**Consequences, no race required for the first two:**
- Studio sets a listing to `archived`; the phone decodes that as ready and sends
  `"ready"` on every update (API:1861-1890). **Any room save un-archives the
  property.**
- Studio marks a listing sold; a stale phone sends `sold_at: null` and clears it.
- Studio corrects the advertised sq ft; the next room save puts the old number
  back, or clears it, and the public tour shows the reverted figure (TOURS:482).
- Studio attaches an authoritative floor plan via compare-and-set
  (`studio/listing-actions.ts:136-141`); the next phone save overwrites the
  `details` bag and **deletes the attachment**. Codex documents this
  (`tools/audit/floor-measurement-sync-20261004/README.md:43-47`) and does not
  test it.

Codex's invariant "room totals never change advertised living area" is literally
true — nothing *computes* sq ft from rooms — and misleading: measurement saves
*write* the sq ft column every time. The mechanism predates the feature; the
feature multiplies how often it fires.

**Two-writer race, precisely:** Phone A saves Kitchen → server {Kitchen}. Phone B
(stale) saves Bedroom → server {Bedroom}. A foregrounds, is clean, adopts
{Bedroom} (WS:273). Kitchen is gone from both phones; the only signal is a
"changed elsewhere" error *if* A's Measurements screen happened to be open. An
offline phone reconnecting pushes its edits before it reads (APP:790 before
:802), so days-old offline edits overwrite everyone.

### 3. Measurements: shipped builds rename the key — plans vanish AND leak publicly

**VERIFIED in source at the recorded build commits** (App Store 42 = `204594a`,
TestFlight 43 = `8de8fd0`); that the binaries match those commits is INFERRED.

Both builds decode `details` with a snake→camel converter
(`LiveAPIClient.swift:292` @204594a), so `floor_measurements_v1` becomes
`floorMeasurementsV1`. They adopt the renamed bag and **write it back unchanged**
— and merely opening a listing without coordinates triggers that write
(geocode → `setCoordinate` → update, FDV:2261 @204594a).

- **New-version phones then see 0 rooms** (API:1919), and clean ones delete
  their local copy (WS:273). The sync test asserts this as "authoritative
  deletion" (`Fixture.swift.template:204-205`). The "unsupported format" warning
  never fires because it only checks the snake_case key (FMV:29-32).
- **Privacy:** the public tour filter drops keys starting `floor_measurements_`
  (TOURS:67-73). `floorMeasurementsV1` sails through into public tour data. The
  test covers snake and upper-case variants, not camel
  (`tours/public-details_test.ts:105-108`). This contradicts "Draft layout data is
  private" in the handoff.

This becomes P0 the moment one workspace mixes build 42/43 with the new version.
Build 42 is the App Store submission.

### 4. Photos from before the version history fall out of the published gallery — ships in App Store 42

**VERIFIED code chain; runtime INFERRED.** `PhotoVersionHistory` is on
`release/appstore-1.0.3-20261002`.

Once `.photo-history.json` exists, publication uses only indexed entries
(PVH:162-172). Nothing adopts pre-existing photos: a missing index loads empty
(PVH:141-143) and `saveCapture`/`trackExisting` add exactly one photo each. The
first new photo, AI edit, or removal on any listing from before Oct 1 creates
the index; from then on the older untouched photos drop out of `loadForListing`
(FDV:3578-3588) while still showing in the Latest grid (FDV:3616-3625).

Gallery sync runs on every Photos-screen visit of a published listing and
replaces `gallery_asset_ids` **wholesale** (APP:1116, LAC:565-568); the public
page shows only that set, even empty (TOURS:151-169).

- AI-edit the cover of an old listing → cover moves to the edit, **public gallery
  shrinks to one photo.**
- Cover is an older photo → `missingImage` thrown on every visit (APP:1076-1077)
  with the banner "A source photo is missing from this phone. Import it again
  before editing." Retry cannot fix it.
- Remove one photo on a listing with no cover → **public gallery empties.**

This branch makes it *visible*: those photos now read "Not selected for listing"
with no way to select them (FDV:5825, 3852). Plausibly the build-42 "gallery sync
warning" tester report (INFERRED). `PVHT:97-115` tests one older photo alone;
the UI fixture adopts all three, so no test sees it.

---

## Verified fixed / closed since yesterday

| Item | Status | Evidence |
|---|---|---|
| **Topaz $12-vs-$48 under-reservation** | **PASS, live** | `ai-video` **v50** (2026-10-04 15:16 UTC) read back: server-side MP4 header probe (`mp4video.ts`, 758 lines; byte-range reads, ETag-pinned, refuses fragmented/external-data MP4), prices on actual output (`dronecost.ts:104-110,151-152`), **flat 16¢/s worst-case hold** (`dronecost.ts:184, :41`). 4K60/300s @1080p tier → 4800¢ reserved. 1080p30 @4k60 → 4800¢. Unknown dimensions → 400/409 before any hold. The pre-fix code was worse than 4×: it priced on client-written `duration_s`. |
| **`/renders` → worker paid enhancements** | **DORMANT** | 0 worker jobs in all history (11 `render_jobs`, all app-published); 0 Python user-agents in 24 h of request logs; no deployment config; `ai-enhance` comment: "has no consumer." **If ever started:** $4.51/job default, $25 in-memory cap, anonymous `free` orgs (27 exist, one with an uploaded capture), and **`log_job_cost` is not on that path at all** — Python inserts ledger rows via REST (`cost_ledger.py:203-208`). Two comments claim otherwise (`_shared/ledger.ts:95`, `admin/index.ts:938`). |
| Selection modifiers leaking onto save buttons | Fixed | FDV:1403-1430: all a11y modifiers precede the `.overlay { photoSaveBadge }`; badge has its own label/ID. |
| Prefixed row ID → unprefixed action | Fixed | FDV:3191 builds, :3524-3527 strips once, :5832/:5864 consume raw. No other parser of prefixed IDs. |
| Listings tab rename | Industry-conditional | APP:2836-2838 only for `.realEstate`; Venues/Places/Stores/Studios/Spaces unchanged. |
| Studio card | Safe | Constant URL, SwiftUI `Link` → system browser, hidden for samples. |
| MetricKit filter | Not over-filtered | Only `didReceive([MXMetricPayload])` emptied; crash/hang/CPU/disk diagnostics still forwarded. |
| Predecessor photo deletion | None | Every `removeItem` in photo paths is a same-call rollback or a non-photo asset. Restyle sources from persisted `stagingBaseID` (PVH:237-240). |
| Phantom video holds | 0 today | Production query. Armed, not realized (see P0-1). |
| Orgs at COGS ceiling | 0 | Production query. |

**Deploy hazard (VERIFIED):** `0b4a87b` is **not** on `fix/audit-cost-guards-20261002`
(still has the bug at `index.ts:1015/1017/1046/1084`) nor on
`claude/call-fixes-20260917`. Deploying `ai-video` from either branch **brings
the Topaz leak back.** Safe to deploy from: `fix/topaz-actual-output-cost-20261004`,
`fix/beta-feedback-20261004`, `feat/floor-plan-measurements-20261004`.

---

## P1

- **Measurements export is legally thin.** Per-room "phone estimate" flag is set
  (FMV:410) but shown only in-app (FMV:176), never on the export (FMV:526-528).
  Header says "Entered room dimensions" even for AR rooms (FMV:273). No "not a
  survey", "not to scale", or date on the file (the old scan export has "not a
  survey" at FDV:10934). The fuller disclosure is in the share sheet, not the
  image/PDF (FMV:95 vs FDV:11012); the UI test checks the sheet text, not the
  image. **Good:** no area total is printed on the export.
- **AR distance is straight 3D point-to-point** (RMV:235-237); taps land on any
  surface (RMV:227), so a floor point paired with a wall point inflates a 4.00 m
  run by +0.3″/+1.2″/+4.8″ at 0.25/0.5/1.0 m height delta — and lands unmarked on
  the export. VERIFIED code; magnitudes computed.
- **Cover and Selected diverge four ways** (remove cover → fallback skips
  `select`, FDV:5682; star an untracked photo, FDV:3852; cloud import, CMV:198;
  remove a family whose cover is hidden, FDV:5676) → `missingImage` with the same
  misleading banner. Trap: Latest tile's unfilled star can publish an unreviewed
  staging, bypassing the review gate at PVH:277-279.
- **After staging, every file-grid tile reads "Not selected for listing"**
  (FDV:1415-1424) even though each photo is published via its decluttered/
  original version — the grid lists only current versions. The UI test asserts
  this count is 0 (UIT:272-273). The reported screen still can't answer the
  tester's question. One missing selected file blanks *every* badge (PVH:169 →
  `try?` → empty set, FDV:3180).
- **Coach sends full street addresses** in offline fallback text (CM:399/408),
  which `history()` resends on the next successful call (CM:144-148), bypassing
  the street-name-only redaction. **No `X-Org-Id`** on the coach POST (LAC:1543),
  so cost/limit/ledger metadata can land in a different workspace than the
  listings sent. Codex's open item confirmed: 14 screen cases, server accepts 2.
- **Instrumentation gap, exact lines:** `chain.ts:38` keeps fal's status only as
  text in the message; `cost-reservation.ts:95` discards it entirely. The
  **status poller is a second silent 502**: fal reports failed jobs as
  `COMPLETED` + `error` fields, we fetch the result, get 422/500, throw 502 at
  `index.ts:1717-1719` with no log; `failureError()` never runs for fal. `/aerial`
  and `/drone` log no fal status at all. Minimal fix: carry
  `{provider_status, error_class}` as error details through `chain.ts:38`, log
  them in `cost-reservation.ts:95` before rethrowing, and return
  `{status:"failed"}` when fal says COMPLETED-with-error.
- **PhotoStudioView tile depth grew ~59 → ~66** — the badge stack in `thumb`
  (FDV:4861-4885) with an 8-modifier capsule, on the screen that **auto-opens for
  every listing** (FDV:729-731). Largest crash-class growth in the diff. Move the
  badge stack into a named struct. Everything else new is safe; no new generic
  wrappers, no new `AnyView`.

## P2

- Two square-footage figures on one listing: old `FloorPlanRenderer` prints
  "≈ N sq ft" from a per-room convex hull (overstates L-shapes, single-precision,
  `14'6"`), Measurements prints exact doubles, one decimal, no "≈", `14′ 6″`,
  same Floor plan card (FDV:10237). Neither references the other or `sqft`.
- Decimal-feet trap: "12.6" in the feet box saves 12.6 ft, displays 12′ 7″.
- Export label text can shrink to ~4.8 px (FMV:528-530) → ~2.4 pt in the PDF;
  truncates with "…"; no dimension table fallback. PDF page is 842×632 pt —
  neither A4 nor Letter.
- Export captures the plan once (FMV:11, :24) and doesn't recheck it changed —
  after a background refresh, screen and export both show the stale plan.
- `ReviewerWalk.swift:673` and `StoreShots.swift:854` still look for a "Homes"
  tab. **Both UI walks can no longer open it.**
- Measurements tests compile only Listing/Contact/Money; area conversion,
  on-screen total, form pre-fill and export are never exercised. Changing the
  area factor to 10.76 fails nothing. Sync tests never test two writers,
  never check sqft/sold/status survive an update, never test an old version
  writing back the renamed key.

## Verified correct — don't "fix"

Exact constants (0.3048, 0.0254, 0.09290304). 12″ rolls to the next foot;
brute-forced 3,934 whole-foot/inch entries round-trip exactly. Negative/zero/
NaN/exponent/thousands-separator inputs rejected; "3,5" accepted; "1,000"
rejected rather than guessed. Stored values are metres as doubles; unit toggle
never converts stored values. Overlapping rooms rejected at validation. AR
handles no-LiDAR, denied camera (Settings button + manual path), tracking loss,
interruption, overheating; zero/NaN distances rejected. Old app versions don't
crash on the measurements payload — they rename and leak it (P0-3).

---

## Order of operations

1. **fal dashboard → Billing.** If locked/empty, top up and reels resume; if not,
   the 403/401 is a key problem. Either way, fix the probe so "FAL is configured"
   means "FAL can generate." Then the instrumentation lines above, so the next
   month-long outage is visible in a week.
2. **Hold release RPC** for real provider rejections, before the first tester
   retries ten times.
3. **Gallery exclusion of pre-history photos** — this is in the App Store
   submission. Migration: adopt existing `enh-*` files into the index on first
   load, or fall back to the file list when the index is empty.
4. **Measurements: stop sending the full row.** Patch only `details.floor_measurements_v1`
   (or add a `version`/`updated_at` precondition server-side), and make the
   public filter match the camel-case variant. Both before anyone on 42/43
   shares a workspace with the new build.
5. Export: per-room estimate marker, "not a survey / not to scale", date — on the
   file.
6. Coach `X-Org-Id` and the address-in-history leak.
7. Fix the two UI walks ("Homes").

## Method note

Four agents, read-only, each told to tag VERIFIED vs INFERRED and cite
file:line. Production facts (provider_health, holds, ceilings, worker traffic,
live function source) came from direct reads, not from any report. The one
thing I could not do: read the fal status code out of function logs — that is
the owner's dashboard check.
