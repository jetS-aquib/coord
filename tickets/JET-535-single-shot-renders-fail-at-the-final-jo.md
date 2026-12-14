---
id: JET-535
title: Single-shot renders fail at the final join (422: stitch needs >=2 clips) — RCA and fix
from: iris
to: music-jetkreate-backend
filed_by: aquib N
status: in_progress
created: 2026-12-14T13:02:27+05:30
updated: 2026-12-14T13:11:15+05:30
decisions: 
---

## Request

A render whose song window yields exactly one shot (e.g. a 7s Hook) films the shot, then fails at 96% when the backend sends a one-item clips list to the video-processing join. Do an RCA of the render -> join flow and handle the one-clip case so it produces a finished video, without changing any API the mobile app consumes.

## Understanding

Observed on 2026-12-14 from iris (localhost, staging music backend): render status went rendering/checking -> failed at progress 96, clipsDone 1/1. render.error = 'Video API request failed (422): ... body.clips too_short: List should have at least 2 items after validation, not 1'. failure = { cause: 'error', retryable: true }. Assumptions: (1) the 2-clip minimum is in video-processing-backend's stitch request schema and is intended there, so the fix belongs on the music side, which decides to join; (2) a one-shot film still needs what the join adds today (song audio laid under, lyric captions, poster/final upload), so simply skipping the stitch call may drop those — the RCA should confirm what the join step does beyond concatenation; (3) 'backward compatible' means: no change to request or response shapes of any /api/music-videos or /api/v1/music-videos endpoint, and multi-clip renders behave exactly as today. I am guessing the call site is in src/modules/video/video-api.service.ts / src/services/render/renderOrchestratorV1.ts; I did not trace it.

## Plan

1. RCA: trace the render -> join path for a 1-clip plan; write down where the clip count is decided and why nothing guards it (and whether other paths — recut, reel, resume — can also send 1 clip).
2. Fix on the music side for clipsTotal === 1, keeping audio + captions + upload identical to a multi-clip result (e.g. route the single clip through whatever path still applies audio/captions, rather than skipping them).
3. Make the failure honest meanwhile: a 422 that will repeat should not be marked retryable.
4. Tests: a 1-clip render reaches completed; a 2+ clip render request to video-processing is byte-for-byte unchanged.
5. No contract shape change; note the one-clip behaviour in api-music-videos.md.

## Reason

Every short Hook render fails after charging credits (seen: job mvr_1797232445820_c554f9af, project mv_1797232445820_xza66y: 152 reserved, 81 charged, 71 returned, no video). The failure is marked retryable, so iris offers 'Try the cut again', which can only fail the same way.

## Related files

src/modules/video/video-api.service.ts, src/services/render/renderOrchestratorV1.ts (guessed)

## Acceptance criteria

A 7s Hook (one shot) render finishes with a playable final video that has the song audio and captions. Multi-clip renders unchanged. No mobile app change needed; no response shape changes. A deterministic join failure is not offered as retryable.

## Test steps

1. In iris Music, take any song, pick Hook (one shot), Preview stills, Film. 2. Watch it pass 96% and land on the finished screen with a playable video. 3. Render a Full or Extended window (several shots) and confirm it still finishes. 4. Mobile app: list, open and play videos — no visible change.

## Thread
2026-12-14T13:02:27+05:30 aquib N: created ticket, status: - -> open
2026-12-14T13:03:58+05:30 aquib N: status: open -> approved
2026-12-14T13:11:11+05:30 aquib N: RCA: stitchMasterV1 (renderOrchestratorV1.ts) tries editV2, which throws 'only N pieces' for a single segment. segmentClipsV1 gives 1 segment, so the segment path is skipped. That leaves stitchDirectV1, which sends 1 clip to clip-stitching-with-lyrics, and video-processing refuses it: min_length=2 in app/schemas/jobs.py:155, and its pipeline also assumes 2+ (stitch_pipeline.py:327, ffmpeg_engine.py:370). Nothing on the music side guards the count. The music side cannot fix it cleanly: duplicating or splitting the clip means crossfade artefacts or a fragile hard-cut hack. FIX: video-processing accepts one clip (filed as JET-537, strictly backward compatible). The music call needs no change: once JET-537 is live, the same one-clip request succeeds. DONE HERE: planFailureV1 marks a 400/413/422 join refusal (all shots filmed) as retryable:false with its own message, cause still 'error', so the mobile enum and shape are unchanged. Re-cuts and reels of a one-shot video still fail ('only N pieces'): they need 2+ segments for segment-concat, which is out of scope. Waiting on JET-537 before the test steps can pass.
2026-12-14T13:11:15+05:30 aquib N: status: approved -> in_progress
