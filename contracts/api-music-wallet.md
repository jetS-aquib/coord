---
owner: iris
status: draft
tickets: JET-585
decisions: D-152
---

# api-music-wallet

The Iris wallet as the music backend calls it, server to server (D-152: Iris owns
music billing). Served by `iris/apps/iris/app/api/internal/music/[...op]/route.ts`;
logic in `apps/iris/lib/music-wallet/`.

## Auth

Every call is `POST /api/internal/music/<op>` with a JSON body and two headers:

```
x-music-timestamp: <unix seconds>
x-music-signature: hex( HMAC-SHA256( key, `${timestamp}.${rawBody}` ) )
key = HMAC-SHA256( IRIS_PARTNER_SECRET, "music-wallet" )   // raw 32 bytes
```

Timestamp must be within ±300 s. No `IRIS_PARTNER_SECRET` on Iris → every op answers 404.

## Errors

`{ code, error }` with: 400 `invalid` (zod `issues` included), 401 `unauthorized`,
404 `not_linked` (call `users/ensure` first), 422 `email_unverified`,
402 `insufficient_credits` (`available`, `required`; hold only), 500 `internal`.

## Keys

Every money key starts `mvideo:` (`music:` is Iris's own ElevenLabs feature).

| Operation | Key |
|---|---|
| Hold at render start | `mvideo:reserve:<jobId>:start` |
| Hold when resuming | `mvideo:reserve:<jobId>:resume:<n>` |
| Hold for a re-film / edit | `mvideo:reserve:<jobId>:refilm:<n>` |
| Final charge (`settle`) | the render's first hold key; other hold keys in `releaseKeys` |
| Call outside a render (`charge`) | `mvideo:call:<logId>` |

Every op is idempotent by key: a repeat returns the first call's result.

## Operations

### `users/ensure`
`{ musicUserId, email, emailVerified, name?, source?: "ios"|"android"|"web"|"iris", skipStarter? }`
→ `{ irisUserId, created }`. Existing link wins; else the Iris user with that email
(case-insensitive); else a new one. Unverified email → 422. An account with no
subscription starts on Iris's default plan (starter credits unless `skipStarter`).
Never changes an existing plan.

### `users/unlink`
`{ musicUserId }` → `{ unlinked: boolean }`. The Iris user and ledger stay.

### `account`
`{ musicUserId }` →
```
{
  available, held,                       // credits
  plan: { id, key, name, monthlyCredits } | null,
  periodEnd: ISO | null,
  factors: { <model>: number },          // credits per cent of USD cost, per music model; 0 = free
  access: {
    models: { <modelId>: { locked, unlock: string|null, maxTier: string|null, maxDuration: number|null } },
    lockedFeatures: string[]             // includes music-tier-demo | music-tier-standard | music-tier-hero
  },
  maxConcurrentVideos,                   // account_limit over plan
  music: { maxPerDay: number|null, maxSongSeconds: number|null, locked, note: string|null },  // person over plan; null = no limit
  catalog: string[]                      // model ids Iris knows (Access rows can only exist for these)
}
```
Models absent from `access.models` are open at default ceilings. All three music models
(`gemini-omni-1.2-flash`, `dreamina-seedance-2-5-260628`, `gemini-3.1-flash-image`) are in
Iris's catalog and follow Access as Studio does, with one exception: **Omni is music's floor.**
Music walks its fallback chain past locked models and ends at `gemini-omni-1.2-flash`, which it
uses even if Access locks it, so music never refuses a render for a locked model or quality.
Why: every plan must be able to render a 3-minute song (JET-587 done-when), and the mobile
builds already in users' hands, including the one in Apple review, have no error code for
"model locked", so a refusal would surface as a broken render. Locking Omni in Access still
gates Studio; to stop music from rendering for a plan or a person, use `music_limits`
(renders a day = 0, or freeze), which comes back as limits old builds already handle.
Admins get their plan's rules (no lock bypass). Read fresh every call.

### `hold`
`{ musicUserId, key, costUsd, model, tier? }` → `{ key, credits, status: "held"|"settled"|"released"|"none" }`.
`costUsd` is the ceiling (music adds its margin). Priced with dims
`{ kind: "video", provider: "jetkreate-music", model }` at the rates in force now.

### `settle`
`{ musicUserId, key, costUsd, model, tier?, releaseKeys?, meta? }` → `{ key, credits, status, uncollected }`.
Releases `releaseKeys`, then turns `key`'s hold into the charge at the real cost
(rates in force now) and returns the difference. If cost > hold + balance, charges
what there is and reports the rest as `uncollected` (also in the usage row's meta,
with `realCostUsd`). `costUsd: 0` records the render and charges nothing.
One `usage_event` per render, surface `music`, feature = tier.

### `charge`
Same body and answer as `settle`, for work with no hold (`mvideo:call:…`).

How a charge shows on Settings → Usage (JET-589), all under the workspace "jetKreate Music":
- With `tier`: a render. Kind video, unit render, feature = tier, shown as "Music video · Standard".
- Without `tier`: a call. Feature = `meta.category` (`other` if none), unit call. Kind: `clips`, `video`,
  `stitch` → video; `stills`, `image` → image; anything else (`song`, `lyrics`, `planning`, `checks`,
  `captions`, …) → agent & writing. So always send `meta.category`, and send `tier` only for renders.
  The kind is also a price dim: a price rule scoped to kind applies by this kind.

### `release`
`{ musicUserId, keys: [key…] }` → `{ released: [{ key, status }] }`.

### `ledger`
`{ musicUserId, keys? }` → `{ entries: [{ key, status, amount, createdAt, settledAt, charge }] }`,
newest first, at most 100; all `mvideo:` keys when `keys` is omitted.

## Iris-side housekeeping

- Studio's 15-minute orphaned-hold sweep skips `mvideo:` keys.
- A music hold still held after 7 days is released by the recovery sweep.
- Price: Atlas → Pricing rules. A rule with provider `jetkreate-music` touches only
  music; a rule on a model id with no provider also touches Studio's use of it.
- Renders a day, longest song, freeze: Atlas → plan or customer → Pricing → Music.
