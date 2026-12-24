---
id: JET-605
title: Remove ffmpeg from the music backend: call video-processing instead
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: open
created: 2026-12-25T02:52:17+05:30
updated: 2026-12-25T02:53:04+05:30
decisions: D-158
---

## Request

The music backend should run no ffmpeg.

## Understanding

In the film pipeline ffmpeg runs in clip QA frames, clip brightness, panel crop and lip-sync slicing; syncCheckV1 is unused and can go. Older shared code uses it too: synthesis.service, thumbnails last frame, audioService MP3. Assumes JET-604 is deployed first. If video-processing cannot answer, checks behave as they do today when ffmpeg fails: brightness keeps the clip, and a QA miss is logged. Compatibility rule (dev's): additive only. The live TestFlight build and current Iris keep working unchanged: no route, field, director id or clip index changes meaning; new fields are optional and absent means today's behaviour; old plans still open, edit and undo.

## Plan

1. Clip QA frames through /frame-extraction, which exists today.
2. After JET-604: brightness, panel crop, voice slices, sound over clip.
3. Find which older shared routes still have callers; move those, list the rest for removal.
4. Delete syncCheckV1 with its scripts.
5. Last: remove ffmpeg from the Dockerfile and fluent-ffmpeg from package.json.

## Reason

Dev decision: all ffmpeg work lives in video-processing-backend.

## Related files

src/pipeline/qa/clipQaV1.ts, src/pipeline/assembly/subShotV1.ts, src/pipeline/casting/panelCropV1.ts, src/pipeline/performance/lipSyncV1.ts, src/pipeline/performance/syncCheckV1.ts, src/modules/video/synthesis.service.ts, src/services/ai/thumbnails.ts, src/services/ai/audioService.ts, Dockerfile, package.json

## Acceptance criteria

No ffmpeg or ffprobe call in src; the image builds without ffmpeg; one full render completes; QA verdicts on stored clips match the old ones.

## Test steps

—

## Thread
2026-12-25T02:52:17+05:30 aquib N: created ticket, status: - -> open
2026-12-25T02:53:04+05:30 aquib N: linked decision D-158 (All ffmpeg work lives in video-processing-backend; the music backend runs none)
