---
id: JET-532
title: Stitch fails with 'No captions found' when the song window has no lyrics; failure not logged
from: iris
to: video-processing-backend
filed_by: aquib N
status: review
created: 2026-12-09T18:06:11+05:30
updated: 2026-12-09T18:11:20+05:30
decisions: 
---

## Request

Make an empty lyrics window a no-caption render instead of a failure, and log job failures to the console.

## Understanding

A windowed lyric render (music backend sends audio window 32.37s..47.01s of a 354s song, showLyrics=true) fails in both /api/v2/segment-concat and /api/v2/clip-stitching-with-lyrics. The cached transcript (006360201947…) has lyrics up to 17.8s and from 54.9s, so audio_window.window() correctly drops every segment, captions.srt is written empty, and CaptionStyleRenderer._render_ass_impl raises RuntimeError('No captions found'). All clips were filmed and passed QC; only the final stitch fails, and resuming fails identically every time. Separately, job_service stores the exception on the job (status=failed) without printing it, so the Python console shows no error at all — it only appears in the music backend log. Assumption: an instrumental window should produce a video with no lyrics rather than a failure; the same raise exists in ffmpeg_engine.py:896 and :1164 (glow/classic styles) and should behave the same.

## Plan

1. In caption_style_renderer.py (_render_ass_impl) and ffmpeg_engine.py (both 'No captions found' sites): when the SRT has zero captions, skip the caption burn and output the video with audio only (log '[CAPTIONS] none in window — skipping').
2. Cover both pipelines: stitch_pipeline.py (clip_stitching_lyrics, segment_concat_lyrics) and stitch_pipeline_v2.py.
3. In job_service.py failure handler (~line 698): print the exception and traceback before manager.update(status='failed').
4. Add a test: windowed lyrics render whose window falls in an instrumental gap returns a video, not a failure.

## Reason

Users picking an instrumental part of a song lose a fully filmed render at the last step, and Resume can never succeed. Seen in iris on render mvr_1796816580438_d0fd62c8 (jobs 791f04e2…, ffe15499…).

## Related files

app/processors/lyrics/caption_style_renderer.py,app/processors/ffmpeg/ffmpeg_engine.py,app/pipeline/stitch_pipeline.py,app/pipeline/stitch_pipeline_v2.py,app/services/job_service.py

## Acceptance criteria

A lyric render with audio window 32.37..47.01 on the 'Sajan Sajan' remix (or any window with no transcript words) completes with a video and no captions; Python console prints the error and traceback for any failed job.

## Test steps

1. Restart the video service, then in iris hit Resume on render mvr_1796816580438_d0fd62c8 (or start a new lyric render on 'Sajan Sajan' with the window 32.37–47.01s).
2. The Python console prints `[CAPTIONS] none in window — skipping (...)`; the job finishes `completed`.
3. Open the output video: clips and audio play, no lyrics on screen.
4. Make any job fail (e.g. submit with a dead clip URL): the console prints `[JOB <id>] failed: ...` and a traceback.
5. `pytest tests/test_empty_caption_window.py` passes (spark, fire, glow, classic, classic+kinetic).

## Thread
2026-12-09T18:06:11+05:30 aquib N: created ticket, status: - -> open
2026-12-09T18:08:27+05:30 aquib N: status: open -> approved
2026-12-09T18:11:07+05:30 aquib N: status: approved -> in_progress
2026-12-09T18:11:20+05:30 aquib N: status: in_progress -> review — Empty SRT now writes a header-only ASS at all 3 sites (renderer, engine glow, engine positioned classic); plain-SRT classic and fire-style overlays take the ASS path when empty. job_service prints failures + traceback. 768 tests pass. Uncommitted.
