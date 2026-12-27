---
id: JET-605
title: Remove ffmpeg from the music backend: call video-processing instead
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-25T02:52:17+05:30
updated: 2026-12-27T20:51:27+05:30
decisions: D-158
---

## Request

The music backend should run no ffmpeg.

## Understanding

In the film pipeline ffmpeg runs in clip QA frames, clip brightness, panel crop and lip-sync slicing; syncCheckV1 is unused and can go. Older shared code uses it too: synthesis.service, thumbnails last frame, audioService MP3. Assumes JET-604 is deployed first. If video-processing cannot answer, checks behave as they do today when ffmpeg fails: brightness keeps the clip, and a QA miss is logged. Compatibility rule (dev's): additive only. The live TestFlight build and current Iris keep working unchanged: no route, field, director id or clip index changes meaning; new fields are optional and absent means today's behaviour; old plans still open, edit and undo. Code rules (dev's, 2026-12-26): simple code; a file opens with two or three lines saying what it does and why; a short JSDoc on each shared function; long history moves out of headers into requests; aim for under 400 lines a file; code sits in the folder of its layer; a split is its own commit that only moves code.

## Plan

1. Clip QA frames through /frame-extraction, which exists today.
2. After JET-604: brightness, panel crop, voice slices, sound over clip.
3. Find which older shared routes still have callers; move those, list the rest for removal.
4. Delete syncCheckV1 with its scripts.
5. Last: remove ffmpeg from the Dockerfile and fluent-ffmpeg from package.json.
6. What is left of synthesis.service (1,595 lines) and video-api.service (1,085) is split by job, or removed where step 3 finds no caller.
7. A test that fails if ffmpeg or ffprobe is called in src again.

## Reason

Dev decision: all ffmpeg work lives in video-processing-backend.

## Related files

src/pipeline/qa/clipQaV1.ts, src/pipeline/assembly/subShotV1.ts, src/pipeline/casting/panelCropV1.ts, src/pipeline/performance/lipSyncV1.ts, src/pipeline/performance/syncCheckV1.ts, src/modules/video/synthesis.service.ts, src/services/ai/thumbnails.ts, src/services/ai/audioService.ts, Dockerfile, package.json

## Acceptance criteria

No ffmpeg or ffprobe call in src; the image builds without ffmpeg; one full render completes; QA verdicts on stored clips match the old ones. The no-ffmpeg test fails on a deliberate call.

## Test steps

The video service must be running the JET-604 build.

1. In local Iris, make a short Draft film with lyrics (uses credits, about 200 for 19 seconds). It finishes with every shot there, sound, and lyrics.
2. Turn on the "I'll direct myself" path or open the lyrics step on a song with no words and type some: the lines spread over the song's real length.
3. Make a short lip-sync film on Seedance (paid, so with the combined test in batch 8): the singer hears the right part of the song and the clip carries it.
4. Stop the video service and start a film: it fails or waits with a clear message, it does not finish with checks silently wrong.
5. Run `npx vitest run src/services/media`: the no-ffmpeg test passes.

## Thread
2026-12-25T02:52:17+05:30 aquib N: created ticket, status: - -> open
2026-12-25T02:53:04+05:30 aquib N: linked decision D-158 (All ffmpeg work lives in video-processing-backend; the music backend runs none)
2026-12-26T15:02:40+05:30 aquib N: Revised 2026-12-26 after the dev's feedback on the plan, before approval: adds splitting or retiring the old video files, and a test that keeps ffmpeg out.
2026-12-27T19:38:18+05:30 aquib N: status: open -> approved
2026-12-27T19:51:16+05:30 aquib N: JET-604 is built (not committed or deployed yet); contract video-media-tools.md. Mapping: darkClipsV1 -> media-measure with brightness; cropPanelsV1 -> panel-crop; lipSyncAudioUrlV1 -> audio-slice; lipSyncFailureV1 and mergeAudioByPath -> sound-over-clip; getClipDuration (musicVideoV1.routes, video.controller) -> media-measure; transcodeWavToMp3 -> audio-slice with only audioUrl; last frame -> frame-extraction. Answered URLs expire, so copy what must last. Left out because only admin routes reach them: stripAudioFromVideo and synthesize (slideshow). detectBeats has no caller.
2026-12-27T20:22:08+05:30 aquib N: status: approved -> in_progress
2026-12-27T20:51:27+05:30 aquib N: status: in_progress -> review
