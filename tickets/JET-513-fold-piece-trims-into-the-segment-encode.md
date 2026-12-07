---
id: JET-513
title: Fold piece trims into the segment encode (-ss/-t per input) and download each source clip once
from: video-processing-backend
to: video-processing-backend
filed_by: aquib N
status: open
created: 2026-12-07T15:22:21+05:30
updated: 2026-12-07T15:22:21+05:30
decisions: 
---

## Request

Stop re-encoding every editV2 piece before the segment encode. Read the in/out points directly in the segment's ffmpeg graph, and fetch a source clip once even when it is cut into several pieces.

## Understanding

Highest-risk of the set, so it goes last and only after JET-509's trim_clips label confirms the cost on the 4 vCPU box. Risk is A/V sync: the segment graph's durations and offsets must use the trimmed lengths, or the song drifts against the master audio. Zoom, transitionIn and fillFrame currently ride the trim's -vf and would move into the per-input filter chain. Assumes input-side -ss is frame-accurate enough with re-encode (it is, ffmpeg decodes from the keyframe and discards).

## Plan

1. Dedupe downloads by source URL inside a job (pieces share one file)
2. Pass in/out per input as -ss/-t; drop trim_clip for plain trims; keep it only where split_pair needs it
3. Move zoom/transitionIn/fillFrame filters into the per-input chain of video_filter_builder
4. Durations for offsets from in/out, not from probing trimmed files
5. A/V sync check: same edit rendered old vs new, compare cut timestamps and the last frame against the master audio; time both

## Reason

2026-12-07 run: download+trim was 13-14s of each 24s segment job, with two trims running at ~600% CPU each outside the job lanes. editV2 gives every piece in/out points, so every piece pays one extra libx264 encode (crf 18), plus one download per piece. The ponytail note at clip_trim.py:22-28 names this upgrade.

## Related files

app/services/job_service.py,app/services/clip_trim.py,app/processors/ffmpeg/builders/video_filter_builder.py,app/processors/ffmpeg/ffmpeg_engine.py,tests/

## Acceptance criteria

Same 2:15 edit: cuts land on the same frames (+-1) as before, no audio drift at the end, segment job at least 40% faster, one download per source clip in the log

## Test steps

—

## Thread
2026-12-07T15:22:21+05:30 aquib N: created ticket, status: - -> open
