# Full-system audit — 2026-10-05

Six read-only agents in parallel over `origin/fix/owner-testing-access-20261005`
(iOS · tour-host Worker · Studio web · backend · privacy/compliance · branding),
plus direct production reads against Supabase `ymgqpbnjpztwjsyvceld` and live
GETs against rendprop.com / studio.rendprop.com. Nothing in the tree was edited
except this file. Every finding is tagged **VERIFIED** (code or production read)
or **INFERRED**. Where an agent inferred something I could check live, I checked
it; those are marked **LIVE**.

Scope note: this deliberately covers what no prior audit did — branding, UX
flows, routing, Studio, compliance. Yesterday's four P0s (reels dead 27 days,
Measurements full-row writes, camelCase key leak, pre-history photos dropping
from galleries) still stand and are not repeated here.

---

## Confirmed in production today (LIVE)

| Claim | Result |
|---|---|
| `photos` table directly writable by any authenticated user | **INSERT=t UPDATE=t DELETE=t** — AI-disclosure flag can be flipped via PostgREST |
| Brokerage pricing internals callable with the public **anon** key | `brokerage_price_cents`, `brokerage_price_floor_cents`, `brokerage_quote` — **all true** |
| Renders bucket public-by-URL (`pub-70303ef2….r2.dev`) | **Yes** — root responds 404 (exists, public); "delete" cannot revoke a shared URL |
| `http://rendprop.com/` and `http://studio.rendprop.com/` | **200, no redirect, no HSTS** on Studio |
| `https://www.rendprop.com/` | **200**, does not redirect to apex |
| pg_cron jobs scheduled | 4 of 5 needed: `account-deletion-drain`, `notification-drain`, `notification-tick`, `purge-app-events`. **`uploads/sweep` is not scheduled anywhere** |
| Stuck video holds | 0 today (armed, not realized) |
| Sandbox Apple transactions on production | 0 (hole is in code; nobody has used it yet) |
| Soft-deleted listings still holding rows | 1 |

---

## TIER 1 — Legal, money, or irreversible data. Fix before growth.

### 1. Every agent's buyer leads go into ONE Rendprop-owned CRM — VERIFIED
`leads/index.ts:57-102` upserts every public lead into a single GoHighLevel
location from env (`GHL_LOCATION_ID`, `:61-63`; acknowledged `_shared/ghl.ts:3`).
Upsert is by email/phone, so a buyer who enquires with two competing agencies
becomes **one contact carrying both agencies' tags**, name/source overwritten by
whoever came last. Agents never see this CRM. Phone is required on the form
(`player.ts:770`) with no consent to calls/texts — if that GHL location runs
automations, **Rendprop is the sender** (TCPA, INFERRED). Account deletion only
reaches leads that have an email (`20261005150445…:321-323`); agents cannot
delete a single lead (API is POST/GET/PATCH only, `leads/index.ts:3-5`); buyers
have no deletion path at all; `marketing` role reads every lead (`0001:227`).
Today: 2 leads, both with email — structural, not yet realized.

### 2. "Delete" doesn't delete — public bucket + soft delete + AI outputs survive — VERIFIED/LIVE
- Listing delete sets `deleted_at` only (`listings/index.ts:279-300`); live
  policy §5 says "associated records go with it."
- Renders bucket is public by URL (LIVE). Studio uploads **every** photo to it at
  upload time, not publish time (`ListingWorkflow.tsx:255` → `uploads:547-550`).
  600-second signed links are theatre: the URL reveals the key and the key works
  forever. Unpublish/revoke cannot take back a shared URL. (`tours/index.ts:390-464`
  only stops handing out *new* URLs.)
- AI outputs land in `ai-router/<org>/…` in that public bucket
  (`_shared/providers/common.ts:387-390,443-471`); **no table references them and
  the deletion inventory doesn't include the prefix** (`…150445:282-311`). They
  survive account deletion. Same for `presenter-private/`.
- iOS delete is fire-and-forget: local wipe first, then `try? await
  api.deleteListing` (`RendpropApp.swift:865-867`). Offline → the public page
  stays live with the agent's contact details and nothing retries. UI promised
  "takes both share links offline."

### 3. Video cost holds never expire → permanent org lockout — VERIFIED (0 today, LIVE)
Only an explicit 4xx releases a hold (`cost-reservation.ts:95-124`); 5xx/timeout
keeps it. `app_video_held_cents` has **no time filter** (`20261004215403:38-47`)
and feeds `org_month_spend_cents`, which gates every video route. Two stuck
Topaz holds (4800¢ each) exceed Team's 6000¢ ceiling → **RP402 on every reel,
aerial, drone and reflection call, forever, across months.** Pro locks after 30
stuck aerial holds. No admin release path exists. With fal having rejected 28
Seedance submits in a row, this is one retry-happy tester from firing.

### 4. Sandbox Apple purchases grant real production plans — VERIFIED (0 today, LIVE)
`applejws.ts:550`: environment "stored, never used to decide trust."
`me/index.ts:1194-1207` and `apple-subscriptions:328-335` accept Sandbox. A
TestFlight tester buying Team in sandbox gets Team allowances + 6000¢/mo COGS on
production; `effective_plan` keeps it 16 days past expiry if no EXPIRED
notification lands. Internal-only TestFlight today; **this is a free-Team hole
the day external TestFlight opens.**

### 5. Re-running an old migration silently restores the Sept 1 plan matrix — VERIFIED
≥12 repo files are recorded live under different version numbers (e.g.
`0010` → …, `20261003020955` → `20261003024724`). **Nothing reads
`schema_migrations`**, and most files are fully re-runnable. Replaying
`0010_pricing_entitlements…:61-81` would set Team to 80/600/40/15/3 seats/8200¢
and `:128-138` redefines `org_month_spend_cents` **without holds**. Only the
newest files guard with md5 checks. Also: `20261005195004/200559` are reported
applied while lower-numbered `20261005024539…181812` are listed as pending.

### 6. Uploads: 200 GiB/day/org, flat, anonymous allowed, no cleanup ever runs — VERIFIED/LIVE
`0037:152` — 2000 tickets + 200 GiB per org per UTC day for **every** plan.
`uploads/index.ts:280` uses `getUser` (allows anonymous). `POST /uploads/sweep`
(48h reservation expiry + staging/multipart cleanup) **has no scheduler** (LIVE:
not in `cron.job`, not in wrangler crons). One anonymous account ≈ 3 TB/month ≈
$45/month compounding, mintable without limit. The R2 lifecycle rules I flagged
on Sept 1 (`_staging/` 1-day, uploads 30-day) remain the only backstop and are a
manual gate nobody has confirmed.

### 7. `photos` directly writable → AI-disclosure bypass — VERIFIED/LIVE
Owner/admin/agent have INSERT/UPDATE/DELETE on `photos` via RLS (`0007:52-60`);
no revoke, no trigger. Any agent — or a stolen Studio token — can `UPDATE photos
SET is_staged=false`, strip the disclosure caption, or repoint `enhanced_key`.
`galleryCaption` and provenance pairing (`listing-actions.ts:28-54`) are
defeated; the delivery kit then exports an altered photo as unaltered
(`delivery-kit.ts:77-78`). Studio itself depends on these grants (`:95,178`),
so the fix is an RPC + revoke, not just a revoke.

### 8. Live `/terms` says "early access, free, won't be charged" while selling IAP — VERIFIED
Live page dated Aug 26, §6. The App Store description links it
(`description.txt:42-44`) and so does Settings (`SettingsView.swift:431`).
Correct subscription terms exist in `legal.ts:175-212` **undeployed**, pending
sign-off. **Guideline 3.1.2 / 2.3 rejection risk on build 42.**

---

## TIER 2 — Compliance and App Review

9. **Mortgage promo on every page, opt-out is dead code** — VERIFIED. `partners`
   on by default (`player.ts:2186`); `show_partners`/`show_financing`/`lender_*`
   are read (`:2137-2191`) but **nothing writes them** — not iOS, Studio, or
   the API; the details allowlist omits them. "Estimated from $X/mo" at a
   hardcoded 6.5% / 20% down (`:2339-2346`) is a Reg Z trigger term with no APR,
   no NMLS ID, no Equal Housing Lender line (INFERRED legal). "Promoted by
   Rendprop … our in-house lending team" reads as Rendprop lending. **And it
   shows on restaurant and gym pages.**
10. **Fair-housing denylist is trivially bypassed** — VERIFIED. Images: only
    blocks people/pets/flags when an "add"-verb is in the same string
    (`fairhousing.ts:195-211,236-240`) — "living room with a young family
    watching TV" passes. Exact-spelling English only (`:397-399`). Aerial
    `style`/`region` checked separately (`ai-video:1121-1122`) → split the
    prompt. The AI classifier is configured (`0018:420-428`) and **nothing calls
    it**. Agent-typed text (details bag, "Nearby places", "The neighborhood") is
    **never gated** and published as-is. No Equal Housing Opportunity statement
    anywhere.
11. **Floor-plan scanning is promised everywhere and unreachable** — VERIFIED.
    Gate is `RoomCaptureSession.isSupported && planExists`
    (`FlythroughDetailView.swift:11020`) — the Start-scan button can never be
    reached by a new user. Promised in App Store description `:15`, review
    notes `:7`, onboarding `:22`, site `index.html:75,298`, `features.html:366`,
    `support.html:56,173`, `llms.txt:3`, Studio `features.ts:13`. `pricing.html`
    says "scan a room" on Starter and "Coming soon" on Pro, same page.
    **Guideline 2.1 metadata mismatch.**
12. **AI disclosure has no server-side gate** — VERIFIED. Server never requires
    provenance before a photo enters the gallery or becomes cover
    (`20261002160344:12-66`); the only guard is iOS (`RendpropApp.swift:1301-1306`)
    and it skips `legacy`-labelled edits incl. some cloud imports. Burned-in
    export label is optional and **never added for MLS exports**
    (`PhotoExport.swift:58-59`). No IPTC/C2PA. Reels carry only a brand
    watermark; the page's reel section has no inline disclosure.
13. **Portfolio `/a/<handle>` is indexable and exposes everything** — VERIFIED
    LIVE. Lists every published listing's address + `/f/` link
    (`portfolio/index.ts:60-67`), ignores per-tour noindex opt-in, no
    `client_mode` filter (white-label client deliveries appear on the
    photographer's branded portfolio), and for team workspaces shows **every
    member's** listings under the org card (`agentcard.ts:48`).
14. **Privacy policy omits processors in use** — VERIFIED: Resend, RentCast,
    Bria direct API, cdnjs/jsDelivr (see tour viewers' IPs). Consent sheet names
    Bria; the policy it links to doesn't. No data-location/transfer disclosure
    (us-west-2). Terms: no governing law, indemnity, legal entity, address, DMCA
    agent, or occupant-consent duty. **Terms acceptance is never recorded.**
15. **Email compliance** — VERIFIED. No postal address anywhere (not in footers,
    not in `legal.ts`); opt-out is "turn these off in the app," not a link
    (`copy.ts:241`); `NOTIFY_FROM_EMAIL` blank in `set-secrets.sh:55`; no
    Reply-To (`email.ts:75-80`) so replies don't reach Aaron@pilk.ai. Trial-ending
    and allowance emails read as marketing → CAN-SPAM applies (INFERRED).
16. **Photographer mode auto-forwards buyer PII to an unverified typed address**
    — VERIFIED (`20261001222809:171-205`); full email text retained
    indefinitely (`:24-44`). Lead alerts go to `profiles.email`, settable without
    verification (`0017:70`).

---

## TIER 3 — Users get stuck (ranked by reach × severity)

17. **Sample tour is unreachable; first value ≈ 14 taps; onboarding's primary
    button is the paywall** — VERIFIED. `demoSection` still exists
    (`RendpropApp.swift:3774-3840`) but commit 288737b swapped it out of Home.
    Listings filters samples (`HomeListingsView.swift:191`). "See plans" is
    primary; "Explore the app first" is caption-sized (`OnboardingView.swift:173-186`).
18. **Publishing on cellular dead-ends** — VERIFIED. "Ask before uploading on
    cellular" defaults on (`:2854`); `publishTour` never passes
    `cellularApproved` (`:1423`); UploadManager throws (`:410-417`); the listing
    screen offers only "Retry publish," which throws again. Only
    RenderStatusView has "Upload now on cellular."
19. **Tab bar `.id(userID:workspace)` wipes every tab's nav + form state** on
    session arrival, first workspace fetch, and Apple sign-in
    (`RendpropApp.swift:3058`). An address being typed is lost.
20. **Non-AI Photos library is behind the AI consent wall** — VERIFIED
    (`FlythroughDetailView.swift:4786-4792`); the "Start with photos" path lands
    there. Decline consent → can't add listing photos at all.
21. **Team invite tapped before onboarding breaks both sign-in AND join** —
    VERIFIED. `model.load()` only runs from tab views; `JoinTeamView` opens over
    onboarding → `prepareLocalAdoption` false → "Your original workspace could
    not be safely saved" / "Finish current uploads…". Retry never helps.
22. **"Upgrade plan" inside Reel Studio / aerial sheet can't open the paywall**
    (single root sheet, `PaywallHost.swift:162`) and **locked AI render tiers
    have no upgrade route at all** (`ReviewSubmitView.swift:340`, no paywall call).
23. **No workspace selected → every listing vanishes and Home creates invisible
    duplicates** — VERIFIED (`:1062-1067`, `:3359-3368`). Offline first launch,
    failed fetch, or removal from a team.
24. **Reel Studio with no photos is a dead end** (`:8620-8625`, no button; list
    captured at open).
25. **Deep links and push routes dropped while any modal is open** (root
    presenters, `:2916-2962`); `/join/<malformed>` and `/f/` → silent no-op; the
    comment claiming "hands back to the system" is wrong for Universal Links.
26. **Buyer-facing tour viewer is a black screen offline** — no `didFail`
    handler, no spinner (`PlayerWebView.swift:51-54`).
27. **Studio ↔ iOS disagree on archive and zero** — VERIFIED. Studio
    `status=archived`; iOS maps archived→ready and uses `sold_at`
    (`LiveAPIClient.swift:2021-2025`) — archived in Studio looks active on the
    phone. Studio stores 0 for beds/sqft/price; iOS treats ≤0 as unset → every
    phone edit of that field is rejected as a CAS conflict, likely on every retry.
28. **Studio CSP blocks every `r2.dev` image** (dashboard thumbnails, floor-plan
    fallback, client photo) — VERIFIED LIVE; **tabs white-screen after each
    deploy** (missing chunk → 200 text/html, no error boundary, all no-store);
    **Apple web secret minted for 180 days with no renewal** (`configure-apple-web.mjs:28-29`).
29. **~60 raw `error.localizedDescription` sites + internal vocabulary** reaching
    users: "upload ticket", "storage receipt", "Server returned status N",
    "Studio revision N", workspace IDs on screen, model-vendor names in the
    consent sheet (full list in agent C §12).
30. **Daily-habit loop has nothing pulling people back** — notification
    permission asked only after first *tour* publish; reel-only users never
    asked; Home on day 2 is the same static stack + "Coming soon" tiles + partner
    ads; lead count loads once and goes stale.

---

## TIER 4 — Branding (a customer would notice)

31. **Studio is a real-estate app for every industry**: "My homes" (`App.tsx:49`),
    "Agent card", "after a showing", Asking price/Bedrooms/Bathrooms/Square feet
    + "123 Oak Street, Austin, TX" shown to restaurants (`ListingWorkflow.tsx:166-172`).
    One destination has **four names**: My homes / Spaces / Properties / listing.
32. **Core iOS screens leak RE words to all industries**: "Your first listing
    starts here" (`HomeListingsView.swift:390`), the entire App Guide
    (`:78-133`, says "Open Listings" when the tab is "Places"), "buyers" ×8 in
    ClientContactView, "Download JPEG for MLS", Ask-AI suggests "share to the
    MLS", Info.plist permission strings say "listing photos", team members are
    called "Agent". 168 ungated RE strings in iOS, ~180 lines in Studio.
33. **Hosted tour page**: "Ask the agent…", "Back to listing", "Made from this
    listing", nav "Rooms", aria "Property media" — on gym pages.
34. **Notifications lie**: render-ready push tells everyone to use "the unbranded
    one for the MLS" (`copy.ts:127`); permission screen says "No marketing…"
    while six categories default on (`PushManager.swift:548-551`).
35. **Dark mode**: 5 unreadable labels (white on `Theme.good`/`warn` ≈1.7:1 —
    "Share MLS link", "Saved", "Generate generic scenery", "Stop recording",
    publication badges); 6 card shadows vanish; ~40 white-on-accent buttons at
    3.5:1 (below AA). Root cause: Theme has no on-accent/on-status colour.
    230 raw-colour and 286 raw-font sites; `PhotoExport.swift` uses zero Theme.
36. **Website logo ≠ App Store icon** (old August mark on all 5 pages, favicon,
    touch icon, JSON-LD); iOS never shows the mark; `og.jpg` has no logo or name.
37. **Beta/dev content in production**: "Coming soon · local tests in TestFlight
    Lab" (`:244`), Coach and Guide mention TestFlight Lab, Studio PromptLibrary
    links 5 external GitHub repos as "unvalidated", Home "COMING SOON" tutorials
    with placeholder entries, Studio loads a raw `pub-….r2.dev` URL.
38. **One allowance, five names**: drone-glide upscales / video quality upgrades /
    drone-glide clips / 4K Premium / Make it 4K. "reels" vs "reel clips".
    inquiry/enquiry/enquires mixed across iOS; "flythrough" vs "fly-through" on
    one page.
39. **Disabled buttons look enabled**: `ScalePressStyle` ignores enabled state
    (`RendpropApp.swift:4013-4020`), violating Theme's own rule (`Theme.swift:56-64`).
40. **Contact rule**: zero skyway.media in customer-visible surfaces ✓.
    Residuals: `events.test.ts` fixtures (8 lines), `docs/context/RENDPROP-CONTEXT.md:81`
    ("Owner: … aaron@skyway.media"), and 352/441 commits authored as
    aaron@skyway.media (history rewrite = owner decision).

---

## TIER 5 — Security/hygiene worth a line each

- Studio sessions in `localStorage` (XSS → session theft; mitigated by strict
  CSP + no injection sinks). Sign-out leaves drafts, chat, upload journals and up
  to 512 MiB of originals in IndexedDB (`clearProjectFiles()` never called).
- `/.vite/manifest.json` publicly served on Studio.
- `connect-src *.r2.cloudflarestorage.com` wildcard = exfil to any R2 bucket.
- Public lead/beacon endpoints read bodies with unbounded `readJson`
  (`leads:219`, `beacon:75`); the repo's own `readJsonLimited` note explains the
  OOM risk. `/f/`,`/u/`,`/a/` are no-store with ~15 sequential DB calls per hit
  and no rate limit; `/s/<uuid>/model` streams 32 MB unthrottled.
- `throwRpc` maps any non-`RPnnn` message to **400 with raw Postgres text**
  (`http.ts:225-234`) at ~14 call sites; ~47 sites echo `${error.message}` to
  clients incl. public `portfolio` and `leads`.
- Idempotency: 120 s dedupe returns 409 with no job reference (client stuck);
  after 120 s photo/voice/chapters double-charge; key not namespaced by route
  (`aividem:{org}:{key}` shared by reel/aerial/drone); dedupe consumed on a 429/402.
- Drift-check refunds mintable with fake inputs (`ai-video:1471-1566`) — 20
  free aerials/month for 20 judge calls at 0.66¢.
- `refund_rate` refunds the *current* window, not the charged one
  (`0014:69-73`, contradicting its own comment).
- "Rolling 30-day" is a fixed window from first use (`0006:36-49`) → up to 2×
  allowance in ~24 h at the boundary. "Calendar month" = UTC; `/me` shows a
  reset time that's 2 pm HST for Hawaii users. Chapters meter and voice meter
  invisible in `/me`, admin, coach.
- Worker/pipeline insert `cost_ledger` directly, skipping `log_job_cost`;
  Python banker's rounding vs SQL half-away (2.5¢ → 2 vs 3).
- `/join` 500s on malformed percent-escapes (LIVE); lead dedup returns
  `deduplicated:true` (oracle); Turnstile siteverify ignores `hostname`/`action`;
  slug generator uses `random()` (~49.5 bits); `absolutize` mangles `//host`.
- `/u/` ships `functionsBase` + anon key + slug — branded data one `GET /tours/<slug>`
  away. `unbranded:true` beacon flag is never read server-side.
- `/s/` and `/spatial-viewer.js` have no HSTS; Worker HTML lacks
  Permissions-Policy/XFO/COOP (static pages have all three); CSP on tour pages
  allows `'unsafe-inline'` + two CDNs.
- No per-plan upload caps, no listing cap, no `deletion_requests(user_id)`
  index, no `memberships(org_id)`-leading index. Deletion refuses >10k listings
  / 50k assets / 25k objects (RP413) while creation has no cap — a mid-size
  brokerage cannot delete itself in-app.
- iOS: imported video keeps QuickTime GPS/device metadata (nothing strips it);
  server accepts and publishes full-precision lat/lng (only iOS rounds); users can
  read their own `profiles.apple_refresh_token` via RLS.
- Missing entirely: data export, security.txt, abuse link on tour pages, Studio
  AI-consent gate, server-side consent record.

---

## Verified fine — don't re-litigate

**Worker/public:** no XSS sink anywhere (every interpolation escaped or
format-checked — full table in agent B); `safeUrl` blocks `javascript:`/`data:`;
both redirects host-fixed; customer HTML is no-store and uncached (no poisoning
possible); `/u/` sanitizer fails closed with a 503 self-check and live `/u/` is
clean; 3D token lives in fragment only, HMAC constant-time, ≤15 min, bound to
scene+revision, scenes are v4 UUIDs, 404 identical for missing/private; AASA
valid on both hosts, appID matches entitlements; hls.js and PlayCanvas SRI-pinned;
`workers_dev=false`.

**Studio:** no cross-tenant IDOR anywhere — every route resolves org via
`X-Org-Id` + exact membership, rejects header/body disagreement, `authorizeListing`
filters by org+listing; presenter RPCs check membership on every true-returning
branch incl. the key variant; no `dangerouslySetInnerHTML`/`innerHTML`/eval;
bearer-token + `credentials:"omit"` = CSRF-safe; bundle contains only the
publishable key; strict CSP, noindex, nosniff. The `owner-testing-access` branch
adds no backdoor — service-only tables/RPCs, member helpers return booleans.

**iOS/compliance:** privacy manifest complete and all 14 types trace to code;
required-reason APIs declared; "tracking: false" holds (no AdSupport/ATT/IDFV,
no pixel); no ATS exceptions; Secrets.plist out of the build; tokens in Keychain;
photos re-encoded (drops GPS EXIF); router never sends media to train-by-default
vendors; every table has RLS and no anon policy exposes customer data;
`presenter_approved_read` is restrictive; analytics purged at 180 days; leads
never reach `app_events`; disclosure renders on both `/f/` and `/u/`; deletion
matrix covers everything except the two prefixes and phone-only CRM contacts.

**Backend:** `bump_rate` atomic; seat cap row-locked (no race); deletion sweeper
leased + fenced; advisory lock keyspaces distinct (64-bit, seeded); Apple JWS
ES256-pinned, 3-cert chain to pinned Root G3, UUID is PK (replay-safe), unknown
types → 200; `trial_ends_at` strict `<` everywhere; no `interval '1 month'`;
all money integer/numeric cents; render job creation idempotent+locked+rechecked;
worker claim is CAS.

---

## Order of operations

1. **Deploy the correct `/terms`** (it's written) and fix the App Store
   description's floor-plan claim. Both are rejection risks on build 42.
2. **Revoke direct DML on `photos`**; route Studio through an RPC. One
   migration. Closes the disclosure bypass.
3. **Revoke anon/authenticated EXECUTE on the three `brokerage_*` functions.**
   One line each.
4. **Hold release + expiry.** Add a TTL and an admin release RPC before the
   first tester retries ten times. The reels outage makes this urgent.
5. **Schedule `uploads/sweep`**, add per-plan upload budgets, confirm the R2
   lifecycle rules exist in the dashboard.
6. **Zone settings:** Always Use HTTPS + www→apex on rendprop.com; HSTS on
   Studio; add `pub-*.r2.dev` to Studio `img-src`.
7. **Per-tenant GHL** (or stop pushing to GHL until it is), TCPA consent on the
   form, lead deletion API, buyer deletion path.
8. **Gate the Apple environment** — reject Sandbox on production, or at minimum
   never grant allowances from it.
9. **Migration guard**: a check against `schema_migrations` name+body hash
   before any apply, and reconcile the ledger drift once.
10. Then the UX blockers in Tier 3 order, then branding in Tier 4 order. The
    `partners` default-on + dead opt-out (#9) belongs with the legal items, not
    the branding ones.

## Method

Six agents, each told to tag VERIFIED/INFERRED and cite file:line, each
read-only via `git show` against the newest branch. Production facts came from
direct reads, not from any agent's report. Two agents reported writing scratch
files to `/tmp` inside the sandbox; nothing in the repo or any connected folder
was touched.
