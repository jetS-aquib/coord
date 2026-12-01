---
id: JET-477
title: Model hygiene: fix legacy Omni guard, lock client model strings, settings ownership, honest AI usage logs
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-01T12:28:12+05:30
updated: 2026-12-01T12:32:03+05:30
decisions: 
---

## Request

—

## Understanding

Phase 0 of the model-agnostic study (plan file: ~/.claude/plans/pasted-content-id-1330-system-wide-distributed-hollerith.md). Small fixes found while tracing every AI call; each is independent and keeps behaviour except the bug it fixes. Assumptions: no live client relies on sending a raw provider model id; the legacy web frontend sends settings keys; only admins should name a model on a render.

## Plan

1. omniVideo.ts:57 compares the resolved id with the DEFAULT key, so every v0 Google video call throws since JET-292; compare keys.
2. /api/user-settings/:userId refuses unless :userId is the caller (or admin).
3. POST /music-videos/:id/render modelKey honoured only for admins.
4. enhanceVideoPrompt textModel and TTS voiceSettings.model resolve through the allowlisted maps, never raw.
5. GenerationLog.provider enum becomes a plain string.
6. Log the two unlogged vision calls (audioService.ts:357, video.controller.ts:345); fix the wrong model at ideaGeneration.ts:138; price thinking tokens.
7. One unit test per fix.

## Reason

Live bugs and open doors every later phase builds on: a raw client model string becomes a way to call any model the moment we add one.

## Related files

src/services/ai/omniVideo.ts, src/routes/user-settings.ts, src/modules/musicVideo/musicVideoV1.routes.ts, src/services/ai/videoService.ts, src/services/ai/audioService.ts, src/models/GenerationLog.ts, src/modules/video/video.controller.ts, src/services/ai/ideaGeneration.ts

## Acceptance criteria

Legacy Google video generates again; PUT on another user's settings is 403; non-admin modelKey on render has no effect; unknown textModel never reaches Google; every vision call writes a GenerationLog row with the right model; thinking tokens show in costUsd.

## Test steps

—

## Thread
2026-12-01T12:28:12+05:30 aquib N: created ticket, status: - -> open
2026-12-01T12:32:03+05:30 aquib N: status: open -> approved
2026-12-01T12:37:02+05:30 aquib N: Built. Changes: legacy Omni guard compares provider ids (omniVideo.ts); /api/user-settings/:userId answers 403 unless it is the caller (router.param); render and create-and-render drop modelKey unless the caller has an admin role; enhanceVideoPrompt and TTS resolve through the key maps; GenerationLog.provider is a free string; describeStyleOfImage and the TTS reference-image call now write GenerationLog rows; generateIdeaTitles logs the model it actually called; thinking tokens are priced at the output rate. Test: src/services/ai/modelHygiene.test.ts (5). Not unit-tested: the modelKey admin check (needs the DB) - see Test steps.
