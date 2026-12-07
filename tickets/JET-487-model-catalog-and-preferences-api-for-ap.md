---
id: JET-487
title: Model catalog and preferences API for apps; render accepts a model choice per slot
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: done
created: 2026-12-01T12:29:04+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: D-115
closed: 2026-12-07
---

## Request

—

## Understanding

Study: ~/.claude/plans/pasted-content-id-1330-system-wide-distributed-hollerith.md. Phase 5a. GET /api/v1/models (per-user projection: assistantText, stillLook, clip), GET/PUT /api/v1/me/model-preferences, optional models on render/create-and-render/estimate, 409 when a choice is unavailable. Clients send catalog ids only.

## Plan

1. Routes + Zod; ETag on catalogVersion+entitlement.
2. Preferences stored on UserSettings.models; legacy fields mapped.
3. Resolver honours a slot only if allowed + entitled + Advanced flag.
4. New contract .coord/contracts/api-models.md.

## Reason

—

## Related files

—

## Acceptance criteria

Old app without models field renders exactly as before; a disallowed id gets 409 with catalogVersion; estimate changes when a pricier clip model is chosen.

## Test steps

1. `npx vitest run src/services/models`: all pass.
2. As a normal user with `advanced-models` off, call `GET /api/v1/models`. It returns `advanced: false` and three slots. `PUT /api/v1/me/model-preferences {"clip":"omni"}` returns 409 `model_unavailable` with `reason: 'advanced'`.
3. Turn `advanced-models` on for that user. The same PUT returns 200 with `effective.clip: 'omni'`. Render without `models`: the plan's `modelSnapshot.steps['render.clip'].reason` is `user`.
4. `POST /:id/render` with `models: {"clip":"seedance-2-5"}` returns 409 `model_unavailable` with `catalogVersion`. The same render with no `models` field renders exactly as before (reason `tier`, or `project`).
5. `POST /api/v1/music-videos/estimate` with `models.clip` set: the call is checked the same way (409 when not allowed). An estimate without it is unchanged. Real pricier clip models arrive with JET-489/490.

## Thread
2026-12-01T12:29:04+05:30 aquib N: created ticket, status: - -> open
2026-12-01T12:29:20+05:30 aquib N: linked decision D-115 (Users pick models only in an opt-in Advanced section with three slots; tiers remain the default)
2026-12-01T14:43:17+05:30 aquib N: status: open -> approved
2026-12-01T14:50:22+05:30 aquib N: Built in music-jetkreate-backend, not committed yet (on top of the uncommitted batch 4). Test steps filled.
2026-12-01T14:50:23+05:30 aquib N: Contract .coord/contracts/api-models.md. Picks: request models > saved (dropped quietly if no longer available) > tier > default. Legacy UserSettings fields (textModel etc.) are NOT mapped into the slots: every user has the defaults stored, so mapping would mark everyone as having picked. Credit hold now prices the render's pinned clip model. Estimate prices via getVideoModelV1, so a catalog-only clip model prices as the default until JET-490.
2026-12-01T14:50:27+05:30 aquib N: status: approved -> in_progress
2026-12-01T14:50:27+05:30 aquib N: status: in_progress -> review — Built, not committed; Test steps filled
2026-12-01T17:14:33+05:30 aquib N: Seen live: a local user's saved Advanced pick stillLook=gemini-2.5-flash-image. That model sometimes answers with no image (4 of 24 stills failed in one render). generateSceneImage now asks once more when an answer has no image and no safety reason.
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
