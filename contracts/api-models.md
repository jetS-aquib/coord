---
owner: music-jetkreate-backend
status: active
---

# /api/v1/models and /api/v1/me/model-preferences: the Advanced model choice

Written by hand (JET-487, D-115, D-114). This file describes the API but does not define it.
The definition is in the code: `music-jetkreate-backend/src/modules/models/models.routes.ts`,
`src/services/models/userModelsV1.ts`, and `renderSchema` / `estimateSchema` in
`src/modules/musicVideo/musicVideoV1.routes.ts`.

Every route needs auth and the request signature. The user is always the token's user.

## The rules

- **Three slots.** `assistantText` (ideas, podcasts, voiceover), `stillLook` (the stills a
  render draws) and `clip` (the video model). Planning and QA models are never the
  person's to choose.
- **Opt-in.** A person can pick only when the PostHog flag `advanced-models` is on for them.
  When PostHog has no answer the flag counts as off. With it off, the app hides the screen,
  and a pick it sends anyway is refused with 409.
- **Catalog ids only.** Send an `id` from `GET /api/v1/models`, never a provider's model
  name.
- **Options.** A slot's options are the models the live catalog allows for that step.
  - An option is `available` when it is switched on for this person.
  - A `preview` model is on only for people inside its `model-<id>` rollout.
  - An `active` model is on unless its switch is off.
- **Automatic.** `null`, or no pick, means Automatic: the tier's model, else the catalog
  default.

## GET /api/v1/models?tier=demo|standard|hero

`tier` is optional. It only changes which clip model `default` names.

```ts
200 {
  catalogVersion: number,          // 0 = the code's built-in models; nothing published yet
  advanced: boolean,               // false: hide the Advanced screen
  slots: Array<{
    slot: 'assistantText' | 'stillLook' | 'clip',
    default: string,               // what Automatic resolves to for this person (and tier)
    options: Array<{
      id: string, label: string, blurb?: string,
      badge?: 'beta',              // a preview model
      available: boolean,
      reason?: 'disabled' | 'rollout',   // why not available
      priceHint?: 'same' | 'more' | 'less', // against `default`; absent when either has no price
      lipSync?: true,              // `clip` only: this model can film singing. Absent = it cannot. JET-667
    }>,
  }>,
}
```

The response carries an ETag, so send `If-None-Match` and an unchanged list comes back as
`304`.

`lipSync` (JET-667) comes from the live catalog (capability `video.lip_sync`), so it can change
without an app release. It is left out on every option when this server cannot film singing. Show
the Lip sync switch only when an `available` option has it. Starting a film checks the same thing.

## GET /api/v1/me/model-preferences

```ts
200 {
  advanced: boolean,
  requested: { assistantText: string|null, stillLook: string|null, clip: string|null }, // what they saved
  effective: { assistantText: string|null, stillLook: string|null, clip: string|null }, // what applies today; null = Automatic
  catalogVersion: number,
}
```

`effective` can differ from `requested`. That happens when a saved model is retired,
switched off, or leaves its rollout, or when Advanced is turned off. Show `requested`
with a note when they differ. Never re-save it on the person's behalf.

## PUT /api/v1/me/model-preferences

The body holds any of `assistantText`, `stillLook` and `clip`, each a catalog id or `null`
(Automatic). Slots left out keep their saved value. Any other key gets a 400.

- **200:** the same shape as GET.
- **409:** if any id in the body is not available, nothing is saved:
  `{ status:'error', code:'model_unavailable', message, details: { slot, id, reason, catalogVersion } }`.
  `reason` is `advanced`, `disabled` or `rollout`.

## Render and estimate

These routes take an optional `models: { stillLook?: string, clip?: string }`:

- `POST /api/v1/music-videos/:id/render`
- `POST /api/v1/music-videos/create-and-render`
- `POST /api/v1/music-videos/estimate`

- **Absent:** the person's saved picks apply, but only those that are still available.
  Then the tier, then the default. An app that never sends `models` renders exactly as
  before.
- **Present:** each pick must be available, or the route answers 409 `model_unavailable`,
  with the same shape as above. Fetch `/api/v1/models` again and ask the person again.
- **create-and-render:** this route answers 202 before the render starts. A refused pick
  shows up on the project as `startError: { code: 'model_unavailable', message, details }`.
  `details` has the same shape as above.
- **estimate:** the price uses `models.clip`, so a pricier clip model raises `typical` and
  `ceiling`.
- **estimate with lip sync (JET-667):** optional `lipSync: true` counts singing shots, which are
  shorter and also pay for the voice video sent with them. The model is `models.clip`, else the
  person's saved pick, else the tier's. When that model cannot film singing, or the person's plan
  does not include it: 400 `lip_sync_unavailable`, `details.reason: 'model'`. Left out = the price as before.
- **Fixed for the render:** the models a render resolves at start are pinned to it. A
  change to the catalog, a switch or a preference never changes a render that is already
  running.
