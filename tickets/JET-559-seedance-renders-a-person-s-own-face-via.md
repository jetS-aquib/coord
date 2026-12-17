---
id: JET-559
title: Seedance renders a person's own face via a temporary BytePlus portrait asset (v0)
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-17T15:35:20+05:30
updated: 2026-12-17T16:59:40+05:30
decisions: 
---

## Request

Let a music video on Iris use your own face photo with Seedance, the way Iris's own video modules already do.

## Understanding

Seedance refuses raw real-face images (JET-557: 4/4). Iris uploads images into the shared AIGC virtual-portrait group and sends asset://<id> as reference_image; no face check. Plan approved in chat 2026-12-17 (~/.claude/plans/enchanted-giggling-hare.md). Assumptions: keys BYTEPLUS_ACCESS_KEY/SECRET_KEY/PROJECT_NAME shared with Iris; we never create a group; at most 2 temporary assets per render named music:<jobId>, deleted when the render ends; shots with that person go reference-only (no start frame). Step 0 probe passed: asset Active in 5 s, Seedance 2.5 clip accepted, face held, asset deleted.

## Plan

1. src/services/ai/byteplusAssetsV1.ts (port of iris assets client: sign, Create/Get/Delete/List).
2. startRenderV1: replace the Seedance+face 400 with uploading face photos as temporary assets.
3. Seedance clips with that person: frames none, asset:// in references.
4. Delete on completed/failed/cancelled + hourly sweep of music: assets older than 24 h.
5. Clear startError on library full / rate limited / review failed.
6. Tests; no API or mobile change.

## Reason

—

## Related files

src/services/ai/byteplusAssetsV1.ts, src/services/render/renderOrchestratorV1.ts, src/models/RenderPlanV1.ts

## Acceptance criteria

Seedance render with a face photo is not refused, the face holds, the music: asset is gone after the render; suite at baseline.

## Test steps

—

## Thread
2026-12-17T15:35:20+05:30 aquib N: created ticket, status: - -> open
2026-12-17T15:38:05+05:30 aquib N: Built, uncommitted (user approved the plan in chat; still needs coord approve). New src/services/ai/byteplusAssetsV1.ts (port of iris assets client, never creates groups) and src/services/render/faceAssetsV1.ts (temporary asset per face photo, max 2 per render, named music:<jobId>, deleted when the run ends, hourly sweep of music: assets older than 24 h, clear messages for library full / rate limit / review failed). Seedance shots with someone's own face: no start frame, asset:// as reference_image; still-failed hold skipped on Seedance. RenderPlanV1.faceAssets added (additive). Startup refuses Seedance+face only when the asset keys are missing. Probe: asset Active in 5 s, Seedance 2.5 clip accepted, face held, asset deleted. Tests: 5 new; suite = baseline. Needs BYTEPLUS_ACCESS_KEY/SECRET_KEY/PROJECT_NAME (+ optional BYTEPLUS_VIRTUAL_PORTRAIT_GROUP_ID) in backend env, same values as Iris.
2026-12-17T16:59:40+05:30 aquib N: status: open -> approved
2026-12-17T17:17:47+05:30 aquib N: Live check, 20 s of GmjHindi-Song3 on Seedance 2.5. Run 1 (mvr_1797507094560_5615a15f): the face asset was accepted, but the co-star's raw call-sheet portrait was refused as 'may contain real person', and the salvage re-filmed from words, so a stranger replaced the face. Fixed: every face in an own-face Seedance shot now goes as an asset (cap 4 per render), and the wordless salvage is skipped for own-face Seedance shots. Run 2 (mvr_1797507617125_7bd9e249): no refusals, the face held (glasses, beard, shirt), and both assets were deleted at the end. final: https://storage.googleapis.com/jetkreate/project_live/video-synthesis/50dcbbeea959498cb88209e07866c04d/final.mp4
