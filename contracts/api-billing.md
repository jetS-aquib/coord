---
owner: music-jetkreate-backend
status: active
---

# /api/v1/billing and /api/admin/billing

Written by hand (JET-421, JET-422), so it describes the API rather than defining it.

**Since JET-587 (D-151, D-152): Iris is the wallet.** The user routes keep their shapes and add
`wallet: "iris"`; amounts are Iris credits. `/me`: `enforced` is always `false` (the server holds
what the person has when it covers the render's floor and answers 402/429 itself); `limits.day/week/month`
are open (`limit: null`); `limits.renders` is the plan's renders a day. `/history`: Iris's music holds
and charges, newest 100, `nextCursor` always null, `id` is the Iris key. Admin money writes
(`users/:id/{freeze,unfreeze,zero,grant,plan}`, `plans` draft/publish/rollback, `/liability`,
`/costs?groupBy=plan|planId=`) answer 410 `moved_to_atlas { atlasUrl }`. `GET /users/:id` returns
`{ irisWallet: { available, held, plan, frozen, music, maxConcurrentVideos } | null, ledger }` (ledger = the
old music wallet, read-only). Refusals at render start: `insufficient_credits`, `account_frozen`,
`concurrent_limit`, `render_limit`, `capacity` (Iris unreachable). `tier_not_in_plan` and `video_too_long` are gone:
a locked quality or model falls back instead (D-153).
The source of truth is the zod schemas in
`music-jetkreate-backend/src/modules/billing/billing.routes.ts`. Credits are the only
unit a user sees, and no user response carries USD (D-100).

## User — `/api/v1/billing` (signed in)

- `GET /me`:
  `{ balance, lowBalance, frozen, enforced, reserveBuffer, freeReshoots, plan: { id, name, refill: { amount, period } | null, rollover }, nextRefillAt | null, limits: { day, week, month, renders } }`.
  Each limit is `{ limit | null, used, left | null, resetsAt }`, and `null` means no
  limit. Windows are calendar day, week and month in the person's own time zone: the first valid
  IANA zone the app sends in the `X-Timezone` request header, kept from then on (it is set once).
  Until one arrives, the plan's zone (Asia/Kolkata) is used. JET-504.
  `enforced: true` from public launch (D-122). `enforced: false` means nothing is refused for credits, so the app must not refuse either.
  `plan.id` is `free` for the public and `trusted` (name "Team") for verified company emails listed in
  PostHog `launch-limits.trusted` (D-121), unless an admin set a plan.
  `reserveBuffer` (e.g. `0.2`) is held on top of an estimate's `ceiling` when a render starts. JET-425.
- `GET /usage?period=day|week|month` (default `week`), or `?from=&to=` (ISO, at most 92 days):
  `{ from, to, total, freeReshootCredits, byCategory[], byFeature[], byModel[], byProject[] }`.
  - `byCategory`, `byFeature` and `byModel` are lists of `{ key, name, credits }`, and each one sums to `total`.
  - Each `byFeature` item also has `category` (one of the categories below). The `video` feature is whole renders, across every category, and has `category: 'video'`. JET-425.
  - `total` is what the ledger charged.
  - Categories are `planning`, `stills`, `clips`, `checks`, `song`, `lyrics`, `captions`, `stitch` and `other`. A render that has not finished yet shows as `held`.
  - A render is counted in the window it started, including everything charged and returned for it since.
  - `byModel` names a model family (for example "Omni video"), never a provider id. It splits the total in proportion to each model's metered work.
  - Each `byProject` item is `{ musicVideoId, title, thumbnail, credits, renders }`.
- `GET /history?cursor=&limit=` (default 30, max 100):
  `{ entries: [{ id, type, label, credits, balanceAfter, createdAt, project?, breakdown? }], nextCursor | null }`.
  - Entries are newest first. To get the next page, pass `nextCursor` as `cursor`.
  - `label` is ready to show, for example "Video: Zaaya, 40 unused credits back", "Weekly refill" or "Special request".
  - A render's settle entry has `breakdown: { charged, freeReshootCredits, byCategory }`.
  - Entry types are `grant`, `refill`, `reserve`, `settle`, `charge`, `refund`, `adjust`, `purchase` and `expire`. `credits` is positive when added and negative when taken.

### Errors on any spending route
| Status | `code` | Extra fields | Meaning |
|---|---|---|---|
| 402 | `insufficient_credits` | `balance`, `needed` | Not enough credits (only when billing is enforced) |
| 403 | `account_frozen` | | The account is on hold |
| 409 | `concurrent_limit` | `limit` | Another render is already running |
| 429 | `daily_limit` / `weekly_limit` / `monthly_limit` / `render_limit` | `resetsAt` | A spending limit for the day, week or month, or the daily render count, was reached |
| 429 | `rate_limited` | `retryAfter` (seconds) | Too many requests in a short time |

`GET /api/v1/music-videos/estimate` returns `credits { floor, typical, ceiling }` for each tier.
The estimate's and the call sheet's credits cover everything the render is charged for when it ends: clips, every
still (portraits, places and redraws too), planning, checks, captions, the stitch and the storyboard. A render with no
later edits is not charged more than `ceiling`. Clips are priced at the resolution that quality films at (JET-597). The extra second filmed per shot is never charged. The storyboard
`create-and-render` writes is part of the render's one charge; if the render never starts it is its own `planning` charge.
The USD fields (`costUsd`, `floor`, `ceiling` beside `credits`) are unchanged and still leave the metered lines out. JET-594.
### The bill and the launch offer (JET-602)
All optional: an older server does not send them, so fall back to the fields below. Credits only.
- `GET /me` has `launchOffer: { endsAt: ISO | null, kinds: [{ kind, percent }] } | null`: the work charged below
  full price now (`percent` 0 = free). `null` = no offer. `endsAt` is for showing; prices change only when an admin publishes them.
- A render's state `credits.bill: { real, charged, free, estimated, lines: [{ kind, real, charged, free }] } | null`.
  `null` until the render settles, and for one settled before JET-602. `real = charged + free`, in the total and on each line;
  the lines add up to the total. `charged` is Iris's own number, the same as `credits.charged`. `free` is what the offer let off,
  an estimate at Iris's rate: say "about" when `estimated` is true.
- An edit proposal has `price: { real, charged, free }`: an estimate for filming, new stills, planning and, on a finished film, cutting it together again (by the length of the whole film).
- `kind`: `film_first_take`, `film_our_redo` (we filmed it again), `film_your_redo` (the person asked), `film_second_take`
  (Hero's second take), `planning`, `stills`, `checks`, `song`, `lyrics`, `captions`, `stitch`, `other`. More can be added:
  show an unknown one as "Other".

A render's state includes `credits { reserved, holding, charged, returned, reshootCredits } | null`.
`reserved` is everything ever held for the render and stays after it settles; `holding` is what is held right now
(0 once settled); `returned` is what came back unused. JET-425.
`GET …/render/:jobId/call-sheet` has `credits { floor, ceiling, held | null, charged | null }`, and an edit proposal has
`credits` beside `costUsd`. Show credits, never `costUsd` (D-100).
A Film now (`create-and-render`) start refused for credits or limits leaves `startError { code, message, details }`
with the same `code` and extra fields (as `details`) as the table above. JET-425.

## Admin — `/api/admin/billing` (admin role; every request goes to AuditLog)

- `GET /rate-card | /plans | /settings`: the active version and its history.
- `GET /:kind/:version`: one version.
- `POST /:kind/draft { payload, note? }`: saves a validated draft. Nothing changes until it is published.
- `POST /:kind/:version/publish`: makes that version live. It takes effect everywhere within 10s.
- `POST /:kind/rollback { version }`: makes an earlier version live again, saved as a new version.
- `POST /rate-card/preview { payload | version, from?, to? }`: prices the window's calls (the last 7 days by default) on both the draft and the live card. Returns `{ current, draft, change, changePct, byModel[] }`. Calls are compared at list price, so free reshoots and the tier multiplier are left out.
- `GET /users/:id`: the account, limits left, and the last 50 ledger entries.
- `POST /users/:id/grant { credits, reason, key? }`: a positive amount is a `grant`, a negative one an `adjust`. Send a fresh `key` for each click: the same key grants only once, and a repeat answers 200 instead of 201.
- `POST /users/:id/plan { planId?, limitsOverride? }`: changes the plan or the per-user limits (`null` means use the plan's). AuditLog keeps the before and after.
- `POST /users/:id/freeze { reason }`, `/unfreeze`, `/zero { reason }`.
- `GET /reports?from=&to=` (the last 7 days by default) returns:
  - `byDayModel[]`: per day and model, `{ date, model, calls, credits, costUsd, creditsUsd, marginUsd }`. Credits here are metered at list price.
  - `ledger`: `{ byType, charged, chargedUsd, freeReshootCredits, refunded }`. `charged` is what users were actually charged.
  - `topSpenders[]`: the top 20.
  - `frozen[]`: frozen accounts.
