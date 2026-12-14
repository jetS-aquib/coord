---
id: JET-537
title: Accept a single clip on the three single-call stitch endpoints (strictly backward compatible)
from: music-jetkreate-backend
to: video-processing-backend
filed_by: aquib N
status: review
created: 2026-12-14T13:10:30+05:30
updated: 2026-12-14T13:13:36+05:30
decisions: 
---

## Request

Let POST /api/{v1,v2}/clip-stitching, /clip-stitching-with-audio and /clip-stitching-with-lyrics accept clips of length 1, producing the same output a multi-clip stitch would (frame, trims, zoom, audio laid under and windowed, captions burnt, finish) with no transitions. STRICTLY BACKWARD COMPATIBLE: every request that is valid today must produce exactly the same output, and no response shape, field, default or status code for a valid request may change. The music mobile app is live on TestFlight and in App Store review against these flows. segment-stitch and segment-concat stay at min 2.

## Understanding

Today min_length=2 is enforced in three places, not one: app/schemas/jobs.py:155 (BaseJobRequest.clips, shared by ClipStitching/AudioStitching/LyricsStitching), app/pipeline/stitch_pipeline.py:327 (get_ordered_clips raises below 2) and app/processors/ffmpeg/ffmpeg_engine.py:370 (analysis below 2 raises). Lowering the schema alone would turn the 422 into a failed job, so the pipeline needs a one-clip path: no similarity/transition analysis, no xfade, just the clip (trimmed/zoomed/framed as requested) with audio and captions as usual. Assumptions: (1) SegmentStitchRequest (jobs.py:407) and SegmentConcatRequest (jobs.py:464) keep min 2, the music side never sends them one; (2) MAX_CLIPS and everything else on the request is unchanged; (3) a 0-clip request stays a 422. Backward compatible means: a request with 2+ clips takes exactly the code path it takes today, byte-for-byte the same command line, so existing renders are unaffected.

## Plan

1. Schema: min_length=1 on BaseJobRequest.clips only; leave Segment* at 2.
2. stitch_pipeline / ffmpeg_engine: when there is exactly one clip, skip transition analysis and xfade and run the clip through the same trim/zoom/frame/audio/caption/finish steps; the 2+ branch is not touched.
3. Tests: 1-clip request on each of the three endpoints (v1 and v2) completes with audio and captions; a 2-clip request builds the identical ffmpeg command it builds today (snapshot); 0 clips still 422; segment-stitch with 1 clip still 422.
4. Note the one-clip behaviour in the stitching contract; no other contract change.

## Reason

JET-535: a render whose song window yields one shot (e.g. a 7s Hook) films that shot, then fails at 96% when music-jetkreate-backend sends one clip to clip-stitching-with-lyrics: 422 too_short 'List should have at least 2 items'. Credits are spent on the shot and no video comes out. The music side has no clean way around it: duplicating or splitting the clip would add crossfade artefacts.

## Related files

app/schemas/jobs.py, app/pipeline/stitch_pipeline.py, app/processors/ffmpeg/ffmpeg_engine.py, tests

## Acceptance criteria

A one-clip clip-stitching-with-lyrics request returns a playable video with the song audio (respecting audio_start/end_seconds) and captions. Every 2+ clip request is unchanged (same command, same output). 0 clips and one-clip segment requests still 422. No change to any response shape.

## Test steps

1. Restart the video service. In the music app (or iris), start a render whose song window yields one shot, e.g. a 7s Hook. It should reach 100% instead of failing at 96%.
2. Play the output. You should see the one shot framed as usual, with the song's audio for the chosen window and the lyrics burnt in. If the window is longer than the shot, the last frame holds.
3. Send `POST /api/v1/clip-stitching-with-lyrics` with `"clips": []`. It should return 422, as before.
4. Send `POST /api/v1/segment-stitch` with one clip. It should return 422, as before.
5. Re-run any normal multi-clip render. It should look the same as before, with crossfades between shots.
6. Run `pytest tests/test_single_clip.py`. All 6 tests should pass.

## Thread
2026-12-14T13:10:30+05:30 aquib N: created ticket, status: - -> open
2026-12-14T13:10:44+05:30 aquib N: status: open -> approved
2026-12-14T13:13:26+05:30 aquib N: status: approved -> in_progress
2026-12-14T13:13:36+05:30 aquib N: status: in_progress -> review — One clip: schema min 1 on BaseJobRequest only (SegmentStitch keeps 2), pipeline skips similarity/transition when there is one clip, engine needs no transition plan when there is one clip. The 2+ path is untouched (transitions still load, same filter graph). Contract video-stitching.md has a 'One clip' section. 774 tests pass. Uncommitted.
