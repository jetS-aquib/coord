---
owner: music-jetkreate-backend
status: active
---

# /api/admin: the admin console's API

Written by hand (JET-426…431, JET-448…458). This file describes the API but does not define
it. The definition is in the code: the zod schemas in `music-jetkreate-backend/src/routes/admin.ts`,
`adminAccess.ts` (roles and the permission for every route), `adminAudit.ts`, `adminOps.ts`,
`src/shared/posthogApi.ts`, `src/modules/billing/billing.routes.ts` + `costsV1.ts` and
`src/modules/finance/`. Billing config routes (`/api/admin/billing/:kind…`) are in [api-billing.md](api-billing.md).
The defaults behind this API (roles, retention, churn, …) are recorded in **D-109**.

Wording (JET-458): **save draft** stores a version that is not live; **make live** puts it live.
- Billing: `POST /billing/:kind/draft` = save draft, `…/:version/publish` = make live.
- Config bundles: `POST /config/:bundle` = save version, `…/:version/activate` = make live.

The route paths are unchanged.

## Access (JET-448)

- **Auth:** every route needs `Authorization: Bearer <access token>` and the request signature, the same as the
  app. Sign in with the normal login. There is no separate admin login.
- **Roles:** `User.role` is one of `owner | ops | support | finance | viewer`. The old value `admin` means owner.
  Anyone else gets `403 FORBIDDEN`. When `flags.posthog.admin` is off, everyone gets `404`.
- **Permissions:** every route maps to one permission (the table is in `adminAccess.ts`, and `GET /meta`
  returns it). A role without that permission gets `403 { code: 'PERMISSION_DENIED', details: { permission } }`.
  Hiding buttons in the console is cosmetic; the backend decides.

  | role | can |
  |---|---|
  | owner | everything (roles, delete user, IP and user agent in the audit log) |
  | ops | read all but finance; suspend, ban, logout, quota; renders, content, flags, kill switches, config save and make live; billing freeze |
  | support | read all but finance; suspend (not ban), logout, export user data; renders, content; grant credits of at most **500** at a time |
  | finance | read all; billing grant (any amount), freeze, zero, plan, rate card / plans / settings; finance inputs and scenarios |
  | viewer | read everything but finance |

- **Recent sign-in (C2):** these routes need a sign-in within the last **10 minutes**, otherwise
  `401 { code: 'REAUTH_REQUIRED' }`. The console asks the admin to sign in again, then retries.
  - `DELETE /users/:id`
  - `POST /users/:id/role`
  - `POST /billing/users/:id/zero`
  - `POST /billing/:kind/:version/publish`
  - `POST /billing/:kind/rollback`
  - `POST /killswitches/:key` with `on: false`

  The sign-in time is the token's `auth_time`. It carries across refreshes, so only a real sign-in resets it.
  Tokens issued before this change have no `auth_time`, so admins sign in once after the deploy.
- **MFA:** not built. See the JET-448 thread.
- **CORS:** `ALLOWED_ORIGINS` (a comma list) replaces the defaults, which include `http://localhost:3100`.
- **Errors (JET-458):** every error from these routes is `{ status: 'error', code, message, details? }`.
  - A failed zod check is `400 { code: 'VALIDATION_ERROR', errors: [{ field, message }] }`.
  - A missing item is `404 { code: 'not_found' }` unless a route below names another code.
  - `401`s from sign-in itself (`TOKEN_EXPIRED`, `INVALID_TOKEN`) also carry `code` and `message`, plus the older `error`.
- **Paging:** cursor everywhere: `?cursor=&limit=` returns `{ …, nextCursor | null }`, newest first. Pass
  `nextCursor` back as `cursor`. `/users` (sort=newest) and `/renders` also return `total`, and still accept the old `skip`.
- **User labels (JET-450):** every row that names a user also has `userEmail`. This covers renders, content, feedback,
  public assets, elements, ledger, the reports' `frozen` and `topSpenders`, search hits and ops stuck renders.
  The audit log has `actorEmail` and `targetLabel`.

## Data source labels (JET-476)

Every `/api/admin` answer, refusals included, carries `X-Data-Source: <comma list>`. The header is exposed to the browser through CORS.

- `posthog`: PostHog's API was asked during this request (HogQL, a person's events, flag definitions). It counts only events the app sent, and lags a little. These answers include `asOf`, the ISO time PostHog ran the query; a cached answer keeps its first time.
- `db`: MongoDB (users, renders, ledger, GenerationLog, audit, API metrics). Exact.
- `server`: the memory of the instance that answered. That covers env flags, circuit breakers and loop beats, plus its own copy of PostHog flags and payloads, which it polls every ~30 seconds. With 2 instances, two calls can differ.

Answers that mix sources also return `sources: { <top-level field>: source }`:

| route | header | `sources` |
|---|---|---|
| `GET /flags` | `server,db` | `{ posthog, limitsEnforced, killSwitches, launchLimits, render: 'server', spendTodayUsd: 'db' }` |
| `GET /killswitches` | `posthog,server` | `{ inPosthog, active: 'posthog', serverSees: 'server' }` |
| `GET /ops/providers` | `server,db` | `{ circuits: 'server', last24h: 'db' }` |
| `GET /config/:bundle` | `db,server` | `{ versions: 'db', live: 'server' }` (`'db'` when `source` is `latest`) |

The other `posthog` routes are `/analytics/*`, `/users/:id/events`, `/posthog/flags*` (each with `asOf`), `/ops/alerts` (also `asOf`), `POST /killswitches/:key`, and `POST /config/:bundle/:version/activate` (`posthog,db`).
`GET /ops/loops` is `server`. `GET /meta` is `db,server`. Everything else is `db`.

`GET /meta` returns `sources: [{ method, route, source }]` for every route. It comes from the same table as the header (`src/routes/adminSources.ts`), and a test fails if a route has no entry.

## Me, search, meta (JET-448, JET-450)

- `GET /me` returns `{ id, email, role, permissions[], authTime, recentAuth, grantLimit | null }`. `grantLimit` is null when the role can grant any amount.
- `GET /search?q=` (at least 2 characters) returns `{ q, hits: [{ type, id, label, sublabel, userId, userEmail, exact }] }`, exact matches first.
  - `type` is `render` (full jobId), `ledger` (idempotency key), `user` (id, part of an email, or name), `music-video` or `podcast` (id or a word of the title).
  - Only types the role can read are returned. Each list is capped at 10.
- `GET /meta` returns everything the console used to hard-code:
  - `roles, permissions, rolePermissions, grantLimit`
  - `userStatuses, authProviders`
  - `renderStatuses` (pipeline order), `terminalStatuses`, `renderStages`, `renderActions`
  - `contentKinds, ledgerTypes, auditKinds, auditActions, configBundles`
  - `killSwitches [{key,label}]`, `plans [{id,name,enabled}]`, `defaultPlanId`
  - `billingKinds, financeKinds`, `namedQueries [{name, segmentable}]`, `segments`
  - `schemas: { rateCard, plans, settings, bundles: { <bundle>: … } }` as JSON Schema (input shape) for form editors.

## Users (JET-428, JET-448, JET-457)

- `GET /users?q=&status=&role=&authProvider=&createdFrom=&createdTo=&sort=newest|oldest|email|name&cursor=&limit=&skip=`
  returns `{ users: [{ id, email, name, role, status, authProvider, createdAt }], total, nextCursor }`.
  - `role=admin` matches every admin role.
  - Cursor paging applies with `sort=newest`. The other sorts use `skip`, and `nextCursor` is then null.
- `GET /users/:id` returns:
  - `user`: profile fields plus `devices`
  - `settings`
  - `quota`: `{ allowanceSeconds, secondsLeft, windowDays, trusted, override, applies }`. `applies: false` while
    credits are enforced: the seconds are then not a limit (D-123).
  - `billing`: `{ balance, frozen, frozenReason, planId, limitsOverride, planSource, timezone, enforced }`, never null.
    `planSource` is `admin` (set by hand), `trusted` (a verified email on the PostHog `launch-limits.trusted`
    list, D-121/D-122) or `default`. `timezone` is the user's IANA zone, or null until the app sends `X-Timezone`.
  - `counts`, `lastLoginAt`, `lastActivityAt`

  `billing` is read the same way as `GET /billing/users/:id`, so the two always agree (JET-458). The first view creates the
  credit account with its signup grant, exactly as the user's first app call would (D-109). This read is logged (`user.view`).
- `GET /users/:id/usage` and `PUT /users/:id/quota { renderSeconds | null }`: unchanged. The quota change is logged with before/after.
- `POST /users/:id/status { status: 'active'|'suspended'|'banned', reason? }` returns `{ userId, status, before }`.
  - `banned` needs `users.ban` (not support).
  - Errors: `409 self_action`, `409 target_is_admin` (any admin role).
- `POST /users/:id/role { role: 'creator'|'owner'|'ops'|'support'|'finance'|'viewer' }` (`'admin'` is stored as `owner`) returns `{ userId, role, before }`.
  - Owner only, and C2.
  - Errors: `409 self_action`, `409 last_owner`.
- `POST /users/:id/logout` returns `{ userId, sessionsRevokedAt }`. Every older token stops working (`401 INVALID_TOKEN`).
- `DELETE /users/:id { confirm: <their email> }` returns `{ success, userId, files }`.
  - Owner only, and C2.
  - Errors: `400 confirm_mismatch`, `409 self_action`, `409 target_is_admin`.
  - The email typed is stored hashed, never plain.
- `GET /users/:id/events?cursor=&limit=`: PostHog events, newest first. Unchanged, and now logged.
- `POST /users/:id/export` (owner and support, JET-457) returns a JSON **download** (`Content-Disposition: attachment`):
  `{ exportedAt, profile, settings, credits: { balance, planId, ledger[] }, musicVideos[], podcasts[], renders[], elements[], feedback[] }`.
  It is metadata only; media stays at its URLs. Logged as `user.export`.

## Renders (JET-429, JET-451, JET-458)

- `GET /renders?status=&userId=&cursor=&limit=&skip=` returns `{ renders: [{ …summary, userEmail, allowedActions }], total, nextCursor }`.
- `GET /renders/:jobId` returns `{ render: { …, userEmail, allowedActions }, plan, cost, calls, callsCostUsd, project, traceId }`.
- `allowedActions` lists exactly what the action routes would accept now:
  - `cancel`: not finished.
  - `resume`: stopped (paused, blocked, failed or cancelled) with clips and no video.
  - `stitch`: blocked, with at least one shot done.
  - `restart`: stuck, meaning a worker status with no live lease and no write for 10 minutes.

  A completed render has `[]`.
- `POST /renders/:jobId/cancel | /resume | /stitch | /restart` returns `{ success, …summary, allowedActions }`.
  - A refused action is `409` (wrong status) or `400` (nothing left).
  - `restart` runs a stuck render again. It claims the lease first, so a run that is actually alive is never doubled.

## Content moderation (JET-429)

Unchanged, plus `userEmail` on rows, and before/after on takedown and restore (`content.hide` / `content.unhide`).
- `GET /{music-videos|podcasts}`
- `GET /{kind}/:id` (renders there include `allowedActions`)
- `POST /{kind}/:id/takedown { reason }`
- `POST /{kind}/:id/restore`
- `GET /feedback`

## Public assets and elements (JET-429)

Unchanged, plus `userEmail` on list rows. Writes are logged as `asset.create|update|delete` and `element.update|delete`, with before/after.

## PostHog through the backend (JET-427, JET-455, JET-456, D-104)

Needs `POSTHOG_PERSONAL_API_KEY` and `POSTHOG_PROJECT_ID`, otherwise `503 posthog_not_configured`.

- `POST /analytics/query { name, from, to, segment? }` returns `{ name, segment, columns[], rows[][], cached }`.
  - The window is at most **92 days**, and results are cached for 60s.
  - `segment` is `all` (the default), `plan` or `cohort` (signup month). It is accepted only by queries marked `segmentable` in `/meta`, and it adds a `segment` column.
  - `cohort` `1970-01-01` means a person with no creation date.

  | name | columns | segmentable |
  |---|---|---|
  | `dau` / `wau` / `mau` | `period, users` | |
  | `signups` | `day, signups` | |
  | `signup_to_first_render` | `signed_up, rendered` | |
  | `retention_weekly` | `segment, cohort, week, users` | ✓ |
  | `renders_per_day` | `day, status, renders` | |
  | `render_failures` | `reason, renders` | |
  | `ai_spend_per_day` | `day, model, cost_usd, calls` | |
  | `activation_funnel` | `segment, step, users`: one row per step (`1 signed_up`, `2 song_read`, `3 plan_approved`, `4 render_completed`) for people who signed up in the window | ✓ |
  | `time_to_first_render` | `segment, people, median_minutes, p90_minutes` | ✓ |
  | `feature_adoption` | `segment, active_users, recut, reel, share, reshoot, edit` (people who used each; divide by `active_users`) | ✓ |
  | `renders_per_active_user` | `week, segment, active_users, renders, per_user` | ✓ |
  | `churn` | `segment, rendered_users, churned`: people whose first completed render was in the window, more than 28 days before `to`; churned = no activity in the 28 days before `to` (D-109) | ✓ |
  | `limit_hits` | `day, kind, hits` | |
  | `ai_quality` | `week, plan_score, reshoots, renders_completed, reshoots_per_render` | |

  - The server now sends `plan_approved` (`{ jobId, afterPreview }`; `afterPreview: true` means the stills were approved too).
  - It sets the person property `plan_id` when an admin changes a plan.
  - Platform, app version and signup source need the mobile client events (JET-373).
  - All the queries above were run against the live project on 2026-11-26.
- `POST /analytics/query { hogql }`: an admin's own SELECT, capped at 1000 rows (unchanged).
- `GET /posthog/flags` returns `{ flags: [{ id, key, name, active, rolloutPercentage | null, conditions, multivariate, payload, updatedAt, groups, allowUserIds, denyUserIds }] }`.
- `POST /posthog/flags { key, description? }` creates a flag that is off and rolled out to nobody, and answers `201` with the flag.
  - The key is lowercase letters, digits, `-` and `_`.
  - Errors: `409 flag_exists`, `409 use_killswitch_route`.
- `PATCH /posthog/flags/:key` takes any of:
  - `active`
  - `rolloutPercentage` (single condition only, otherwise `409 flag_too_complex`)
  - `payload`
  - `conditions: [{ rolloutPercentage, properties?: [{ key, value, operator? }] }]`: replaces the release conditions. Person properties only; `operator` defaults to `exact`.
  - `allowUserIds` / `allowEmails`: always on. Replaces the list; `[]` clears it.
  - `denyUserIds` / `denyEmails`: always off.

  Emails become user ids on the server, so no email is sent to PostHog. An unknown email is `400 unknown_emails { details: { emails } }`.
  Servers see the change within about 30 seconds. Kill switch keys give `409 use_killswitch_route`.
- `DELETE /posthog/flags/:key` switches the flag off and archives it (PostHog's soft delete), returning `{ key, archived: true }`.
- `GET /posthog/flags/:key/usage` returns `$feature_flag_called` by `day, response, calls` for the last 30 days.
  The server evaluates flags without sending these events, so only client evaluations show up.
- `GET /killswitches` returns `{ switches: [{ key, label, inPosthog, active, serverSees }] }`. The switches are renders, sign-ups, catalogue, best tier, publish kit and push.
- `POST /killswitches/:key { on }` returns `{ key, on }`. Switching off is C2. Needs `killswitch.write` (ops, owner).

## Config bundles (JET-430)

Unchanged:
- `GET /config/:bundle`
- `GET /config/:bundle/:version`
- `POST /config/:bundle` (save version, `201`)
- `POST /config/:bundle/:version/activate` (make live)

Writes are logged as `config.save` and `config.activate`, with before/after.

JET-482 (D-114): the live version is held in Mongo, not in PostHog. Activate moves it there first, then copies it into the `ui-config` flag for apps. The response adds `mirrored: boolean`, which is `false` when the version is live but PostHog was not updated, and `uiConfig` is then `null`. The `config.activate` audit row's before/after is now `{version}` (plus `mirrored`). `GET /config/:bundle` reports `source: "mongo"` once any bundle has been activated.

## Model catalog (JET-483, JET-484, D-112, D-113)

Permissions:
- Read: `models.read`, which every role has.
- Save and test: `models.write`, held by owner and ops.
- Make live: `models.activate`, held by owner and ops. It is C2, so it needs a sign-in within the last 10 minutes.

This catalog is never served to apps. The generic `/config/models` routes answer 404.

- `GET /models` returns `{ live: number|null, versions: [{ version, publishedBy, createdAt, live }], steps: [{ id, kind, requires: string[] }] }`. `live: null` means no catalog has been made live yet, so the code's built-in models are in use (version 0).
- `GET /models/usage?from&to&groupBy=model|step|version` reads the usage log. The default range is the last 7 days. It returns `{ from, to, groupBy, rows: [{ key, calls, failed, errorRate, costUsd, avgMs }] }`.
- `GET /models/:version` returns `{ version, publishedBy, createdAt, catalog, validation: { errors, warnings } }`. The validation is checked against this build at the time of the request.
- `POST /models` saves a version. The body is `{ payload: Catalog }`. It returns `201 { version, validation }`.
  - A payload of the wrong shape gets `400`.
  - A catalog this build cannot run gets `422 { code: 'catalog_invalid', details: { errors, warnings } }`.
  - A saved version is not live.
- `POST /models/:version/test` runs smoke tests. The body is `{ steps?: string[], models?: string[] }`.
  - It makes one tiny real call per (model, step) pair for text and vision steps. Image and video pairs come back `ok: null` with `skipped`.
  - The limit is 30 calls; more gets `400 too_many_calls`.
  - It returns `{ version, jobId, results: [{ step, model, ok, latencyMs?, sample?, usage?, error?, skipped? }] }`.
  - The calls are logged under `jobId` and never charged to a user.
- `POST /models/:version/activate` makes a version live. It is validated again first, and an invalid one gets `422 catalog_invalid`. It returns `{ version, was, validation }`.
  - New work picks the version up within 10 seconds. Renders already running keep the models they pinned.
  - Activating an older version is the rollback.

Audit actions: `models.save`, `models.test` and `models.activate`.

`Catalog` is `{ models: Model[], policy: { steps: { [stepId]: { default, allowed[] } }, tiers: { demo|standard|hero: { [stepId]: modelId } }, resolutions?: { demo?, standard?, hero? } } }`.
- `Model` is `{ id, kinds[], adapter, provider, apiModel, credentialRef?, capabilities[], pricing?: { inPer1M?, outPer1M?, perSecond?, perSecondByResolution? }, status: active|preview|deprecated|disabled|legacy, replacedBy?, limits?: { minDurationSec?, maxDurationSec?, maxResolution? }, providerOptions?: { seamThreshold?, pinStartInstruction? }, label?, blurb? }`.
- `credentialRef` is the name of an environment variable, never the key itself.
- Video `adapter` is `google-interactions` (Omni) or `byteplus` (Seedance, JET-491). A Seedance model can be allowed for `render.clip` only on a server with `BYTEPLUS_API_KEY` set. The built-in catalog does not allow it (D-116).
- Video models (JET-490, JET-492):
  - `limits`: the clip lengths the model takes.
  - `providerOptions.seamThreshold`: the seam score over which a clip is re-rendered.
  - `providerOptions.pinStartInstruction`: the words appended to a start-pinned clip's prompt in place of Omni's.
  - All three are pinned with each render at start. Set the last two from measurements (`scripts/rnd/seedance.ts`), not by guessing.
- Resolution (JET-597), one of `360p | 480p | 720p | 1080p | 4k`. All three fields are optional; a catalog without them uses the built-in values.
  - `policy.resolutions`: what each quality films at, on every clip model. Built in: demo and standard `720p`, hero `1080p`.
  - `limits.maxResolution`: never film this model larger, whatever the quality asks.
  - `pricing.perSecondByResolution`: USD per second at each size (`perSecond` stays the 720p price). A size with no price, here or built in, is never filmed.
  - A model that cannot film at the asked size uses its largest below it. The person's plan can lower it too, never under 720p.
  - The size is pinned at start, and the estimate, hold, usage rows and charge all use its price. Renders from before stay at 720p.
- A model without `video.end_frame` (Seedance) gets no closing stills and is scored on its opening frame only.
- `GET /meta` → `schemas.bundles.models` has the JSON Schema.

`GET /renders/:jobId` also returns:
- `render.models`: the render's pinned model snapshot, or null for a render from before JET-478.
- `step`, `modelId` and `catalogVersion` on each call.

## QA lab (JET-533, D-143). qa.read: everyone; qa.write, qa.activate: owner and ops

- `GET /qa/verdicts?jobId&target&verdict=pass|fail&kind&labelled=true|false&limit&before` → `{ verdicts, next }`
  (one row per QA check on a render: target, step, model, rulesVersion, answer, failures[{kind, sentence}], verdict, assetUrl, context; kept 90 days).
- `POST /qa/verdicts/:id/label { expected: { <kind>: bool }, note? }` → 201 `{ caseId }` (copies the asset into qa-cases/; seam is 422).
- `GET /qa/cases`, `POST /qa/cases { target, assetUrl (our bucket only), context, expected, note? }`, `PATCH /qa/cases/:id { expected?, note?, archived? }`.
- `GET /qa/rules` → `{ live, versions, seed: { acts, criteria, cut, kinds } }`; `GET /qa/rules/:version`;
  `POST /qa/rules { payload: { asks?, acts?, note? } }` → saved version; `POST /qa/rules/:version/activate` (re-auth, C2).
- `POST /qa/runs { rulesVersion: n|'seed'|'live', caseIds? }` → 202 `{ runId }`; `GET /qa/runs` (a run 'running' over 2h shows 'stalled');
  `GET /qa/runs/:id` → `{ run (byKind: { <kind>: { tp, fp, fn, tn, precision, recall } }, costUsd, durationMs), baseline, deltas }`.

## Location library (JET-571, D-142). content.read / content.write

- `GET /library/places?tag&limit` → `{ places: [{ id, name, description, imageUrl, tags, licence, credit: { author, sourceUrl, licenceUrl }, uses }] }`.
- `POST /library/places { imageUrl (our bucket only), tags, licence, credit, name?, description? }` → 201 `{ place }`.
  Tags: `director:<id>|any`, `place:<kebab>`, `region:<slug>`, `time:dawn|day|golden|dusk|night`; at least one `director:`.
  Missing name/description are read from the photo.
- `PATCH /library/places/:id` (same fields, partial) → `{ place }`; `DELETE /library/places/:id` → 204 (renders keep their plate).

## Director studio (JET-572, D-143). config.read / config.write; activate: config.activate + re-auth (C2)

- `GET /directors` → `{ directors: [{ id, name, knownFor, avatarUrl }] }`: live names and pictures, for chips and pickers (places, references).
  `avatarUrl` is '' when no art exists. Show the name, never the id.
- `GET /directors/specs` → `{ live (null = the TypeScript), versions: [{ version, note, directors, publishedBy, createdAt, live }], seed: [{ id, name, avatarUrl, knownFor, ...tunable }] }`.
- `GET /directors/specs/:version|seed|live` → `{ version, directors: { <id>: override }, resolved: [every director as it renders] }`.
- `POST /directors/specs { payload: { directors: { <id>: override }, note } }` → 201 saved (not live). Refused (400) when a field is out of
  range or two directors would share a lane ratio, cut percentile or camera vocabulary. Overridable: name, intro, knownFor,
  performanceRatio, cutFastPercentile, ladderShift, narrativeMoves, performanceMoves, illustrateOnHook, disjunctiveOnBridge,
  locations, cast (max 3), traits, voice, craft{motion,atmosphere,blocking}, spec{pace,motifShare,heroColour,paletteArc,banned,camera,graphics}.
- `POST /directors/specs/:version/activate` (C2) → `{ version, was }`; making an older version live is the rollback. New renders only.
- `POST /directors/references { videoUrl? (an upload to our bucket), videoUrls?: [up to 10 public YouTube or public storage.googleapis.com links], title?, note?, directorId? }`
  → 202 `{ referenceId, status, references: [{ referenceId, source: upload|gcs|youtube, sourceUrl, status }] }`: one reference per video,
  read one at a time in the background. An upload is deleted once read; a public GCS link is read where it is and kept; a YouTube
  link is copied into our bucket by video-processing (`/api/v1/video-fetch`, JET-579), read, then the copy is deleted.
  Until JET-579 ships, a YouTube reference ends `failed` with the reason in `error`. `GET /directors/references?directorId`, `GET|DELETE /directors/references/:id`
  (`status: analysing|done|failed`, `source`, `sourceUrl`, `analysis: { measured, grammar: { summary, shotTypes, cameraMoves, placeKinds, storyBeats, ... }, suggested }`).
  `grammar.summary` is the video's report: 2-3 plain sentences on what stands out and what is worth taking.
  `measured` is video-processing's `/api/v1/video-analysis` answer (contract `video-analysis.md`, JET-577); a full read (measure + frames + one vision call) took ~20s on a finished render.
- `POST /directors/proposals { directorId, referenceIds, base?: n|'seed'|'live' }` → `{ override, takeaways, why, problem ('' = valid), payload (ready for POST /specs) }`. Not saved.
  `takeaways: [{ path, from, to, why, references: [referenceId], conflict, recommended }]`: one per field the references suggest
  changing, at most one per field (so two never fight). `path` is a field or `craft.x` / `spec.x`. `recommended` = no conflict with
  who the director is and valid on its own; `override` and `payload` hold the recommended ones only. To take others, set `to` at
  `path` in `payload.directors[directorId]` (or drop one) and POST /specs, which validates the whole version.
  A change that would make two directors alike, or that the AI gave no reason for, comes back with `conflict` set. Takes ~5s; `502 proposal_unfinished` = try again.
- `POST /directors/specs/:version|seed|live/tests { projectId }` → 202 `{ testId, jobId, directorId }`: a full (paid) render of that project
  under that version; the project's own director is the one tested. `GET /directors/tests?specsVersion&directorId`;
  `POST /directors/tests/:id/score` → the test with `score: { qa: { checks, fails, byKind }, video: { cuts, shots, motion, palette } }` (409 until the video exists).

## Billing (JET-430, JET-452)

- `GET /billing/users/:id` now answers `404` for a user that doesn't exist, instead of creating an account.
- Every billing write is logged with before/after:
  - `billing.grant` (balance before and after)
  - `billing.freeze`, `billing.unfreeze`, `billing.zero`
  - `billing.plan`
  - `billing.config.draft`, `billing.config.publish`, `billing.config.rollback`
- `POST /billing/users/:id/grant`: support (without `billing.write`) gets `403 PERMISSION_DENIED` above 500 credits.
- `GET /billing/ledger?userId=&kind=&from=&to=&cursor=&limit=` returns `{ entries: [{ …, userEmail }], nextCursor }`.
- `GET /billing/reports`: unchanged, plus `userEmail` on `topSpenders` and `frozen`.
- `GET /billing/costs?from=&to=&groupBy=day|provider|model|feature|category|user|plan&userId=&model=&provider=&feature=&category=&planId=`
  returns `{ from, to, groupBy, rows: [{ key, calls, tokens, callSeconds, costUsd, credits }], total: { calls, costUsd, credits } }`.
  - The window is at most 92 days and defaults to the last 7 days.
  - Successful calls only, the same as `/reports`, so the day totals reconcile.
  - `groupBy=user` adds `userEmail`.
  - `callSeconds` is time spent in calls, not video length.
- `GET /billing/work-costs?from=&to=` (JET-602) returns `{ from, to, rows, totals }`: AI cost by kind of work, why it ran, and who it was for.
  - `rows: [{ purpose, kind, reason, calls, failedCalls, costUsd, failedUsd, estimatedUsd }]`, biggest cost first.
  - `purpose` is `customer` or `test`; `reason` is `first_take`, `our_redo`, `your_redo`, `second_take` or `song_version`. `(none)` = logged before it was recorded.
  - `totals` is USD per purpose. Failed calls are included, unlike `/billing/costs`; `costUsd - failedUsd` matches it.
  - Same window rules as `/billing/costs`.
- `GET /billing/unit-costs?from=&to=` returns:
  - `completedRenders`, `costPerCompletedRenderUsd`, `costPerRenderSecondUsd`
  - `activeUsers`, `totalCostUsd`, `costPerActiveUserUsd`
  - `waste: { costUsd, byReason: [{ reason, renders, costUsd }] }`
  - `estimateAccuracy: { renders, belowFloor, withinRange, aboveCeiling, measuredOverFloor }`

  Definitions (D-109): an active user had at least one AI call in the window. A render's cost is every call it made, the same as `callsCostUsd` on `/renders/:jobId`. Waste is renders that ended failed or cancelled in the window.
- `GET /billing/liability` returns:
  - `{ at, credits, creditsUsd, creditsPerUsd, accounts }`
  - `byPlan: [{ planId, accounts, credits }]`
  - `lowBalance: { threshold, accounts }`
  - `breakage90d: { issued, expired, rate }`

## Finance (JET-453). finance.read / finance.write: owner and finance

Stored versioned, like billing config: save a draft, make it live, roll back. USD is the currency of record; enter an INR bill at that month's `fx` rate.

- `GET /finance/inputs` and `GET /finance/scenarios` return `{ kind, active, history }`.
- `GET /finance/:kind/:version`.
- `POST /finance/:kind/draft { payload, note? }` (`201`).
- `POST /finance/:kind/:version/publish`.
- `POST /finance/:kind/rollback { version }` (`201`).

`kind` is `inputs` or `scenarios`.

- **inputs payload:**
  - `lines: [{ month: 'YYYY-MM', category, kind: 'fixed'|'variable', amountUsd, note }]`
  - `cash: [{ month, amountUsd }]` (cash at month end)
  - `revenue: [{ month, amountUsd }]` (until payments exist)
  - `fx: [{ month, inrPerUsd }]`

  `category` is `ai-provider:<name>`, `gcs`, `compute`, `db`, `posthog`, `email`, `people`, `tools`, `marketing` or `other`.
- **scenarios payload:** `{ scenarios: [{ id, name, startMonth, horizonMonths (1–60), startingCashUsd?, inputs: [{ key, kind: 'cost'|'revenue', monthlyUsd, growthPctPerMonth, source, confidence }], multipliers: { worst, expected, best } }] }`.
  Costs are multiplied by the multiplier and revenue divided by it.
- `GET /finance/burn?from=YYYY-MM&to=YYYY-MM` (default the last 12 months) returns:
  - `{ inputsVersion, inputsPublishedAt, months }`
  - each month: `{ month, costUsd, revenueUsd, netBurnUsd, fixedUsd, byCategory, aiProviders: [{ provider, invoiceUsd | null, measuredUsd, varianceUsd | null }] }`

  Once an AI invoice is entered for a month, it replaces the measured AI cost in that month's burn.
- `GET /finance/runway` returns `{ cashUsd, cashMonth, months[], avgNetBurnUsd, runwayMonths | null }`.
  Runway is cash divided by the average net burn of the last 3 finished months with data. It is null when not burning.
- `GET /finance/scenarios/:id/projection?version=` returns `{ scenario, version, startingCashUsd, months: [{ month, worst, expected, best, actual | null }] }`.
  - Each case is `{ costUsd, revenueUsd, netBurnUsd, cashUsd }`.
  - It is reproducible from the stored version alone.
  - `actual` comes from `/burn`.

## Ops (JET-451). ops.read: everyone but finance

- `GET /ops/pipeline?stuckMinutes=10` returns:
  - `{ at, stuckMinutes }`
  - `inFlight: [{ status, stage, renders }]`
  - `stuck: [{ jobId, userId, userEmail, status, stage, leaseOwner, leaseUntil, updatedAt, quietMinutes, allowedActions: ['restart','cancel'] }]`
  - `last24h: { renders, medianPhaseMs: { <phase>: ms }, clipRetryRate, failureReasons: [{ reason, renders }] }`
- `GET /ops/providers` returns `{ at, circuits, last24h: { <provider>: [{ hour, calls, failed, errorRate, p50Ms, p95Ms }] } }`.
  Circuits are the live breakers. History comes from GenerationLog.
- `GET /ops/api?from=&to=` (default 24h, at most 7 days) returns:
  - `total: { requests, rpm, rate5xx, rate4xx, avgMs, p50Ms, p95Ms }`
  - `groups: [{ group, …same }]`
  - `hourly: [{ hour, requests, err5xx, p95Ms }]`

  Data is collected from deploy onward, one row per minute, route group and instance, kept 30 days. A route group is the first 3 path segments with ids collapsed, for example `api/music-videos/:id`. p50 and p95 are histogram bucket edges (50, 100, 250, 500 ms, 1, 2.5, 5, 10, 30, 60 s), not exact.
- `GET /ops/alerts` returns `{ alerts: [{ timestamp, kind, text, host, userId }] }`: `server_alert` events from the last 7 days (PostHog).
- `GET /ops/loops` returns `{ instance, startedAt, loops: { <name>: { lastRunAt, runs, lastError, lastErrorAt } } }`.
  - Loops: `song-read-sweeper`, `render-lease-heartbeat`, `render-resume-startup`, `job-recovery-startup`, `api-metrics-flush`.
  - The view is of the process that answered.

## Audit log (JET-431, JET-449)

- **What is written:** one row per admin write, plus personal-data views.
  - Row shape: `{ actor: 'admin:<id>', actorEmail, kind, action, target, before, after, payload: { route, status, query, body }, ip, userAgent, timestamp }`.
  - `kind` is `write`, `read` (personal-data views: `user.view`, `user.view_events`, `user.view_usage`, `billing.view_user`, `admin.export`) or `auth` (`user.signup`, `user.login`, `user.login_failed`).
  - Bodies, queries and before/after are redacted before writing: passwords, tokens and secrets become `[redacted]`, and emails become `sha256:<16 hex>`.
  - Rows expire after **400 days**.
  - When an account is deleted, its rows keep who did what, but lose the user's ip and user agent.
- **Action names** (all in `/meta` `auditActions`):
  - users: `user.status|role|logout|delete|quota|export`
  - renders: `render.cancel|resume|stitch|restart`
  - content: `content.hide|unhide`, `asset.*`, `element.*`
  - flags: `flag.create|update|archive`, `killswitch.update`
  - config: `config.save|activate`
  - billing: `billing.grant|freeze|unfreeze|zero|plan`, `billing.config.draft|publish|rollback`
  - finance: `finance.draft|publish|rollback`

  Rows from before this change keep their old `admin.<METHOD> <route>` names.
- `GET /audit?kind=write|read|auth|all&actor=&action=&target=&from=&to=&cursor=&limit=` (default `kind=write`, limit 50, max 200)
  returns `{ entries, nextCursor }`, newest first. Paging never repeats or skips a row.
  - `action` is a prefix (`billing.`, `user.status`).
  - Each entry has `actorEmail` and `targetLabel` (the email when the target is a user).
  - `ip` and `userAgent` are returned only to owners.
- `GET /audit/:id` returns one row, in the same view.
- `POST /audit/export { what, filters?, rows? }` returns `{ ok: true }`. The console calls it when it exports a CSV, so the export is on the record as `admin.export`.

## Flags and limits

- `GET /flags`: unchanged.
