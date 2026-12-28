---
id: JET-511
title: Degrade, don't crash: one gate for heavy CPU work (trims, encodes, burns, Demucs), a queue cap with 503 + Retry-After, Mongo off the event loop
from: video-processing-backend
to: video-processing-backend
filed_by: aquib N
status: approved
created: 2026-12-07T15:21:51+05:30
updated: 2026-12-08T11:55:04+05:30
decisions: D-125
---

## Request

Under load the service should get slower and then politely refuse new work, never OOM or freeze. Today nothing limits concurrent heavy work and nothing answers busy.

## Understanding

Two layers. First, a process-wide gate (BoundedSemaphore, ~3 slots on 4 vCPU) around every heavy subprocess/model call, with -threads = cpus // slots on every ffmpeg we spawn, and nice for ffmpeg. Work waits for a slot instead of piling on, so this alone changes no API behaviour. Second, a cap on accepted-but-unfinished jobs; above it, new render/read submits get 503 with Retry-After. Assumes music-jetkreate-backend does not retry a 503 on submit today (it retries polls on 5xx/429, video-api.service.ts:726, but not POSTs), so the cap ships off by default until the music side honours it — filed separately.

## Plan

1. app/core: one heavy_gate (slots from env, default cpus//1.3 rounded down, min 1) + helper to wrap subprocess runs
2. Use it in clip_trim, FFmpegEngine._run, caption_style_renderer.burn, compositor, finish_master, separator (Demucs)
3. Add -threads to the ffmpeg calls that lack it; prefix ffmpeg with nice -n 10
4. Job cap: count jobs not yet finished; above MAX_PENDING_JOBS (default unset = off) return 503 + Retry-After on submit routes and song-read/transcription
5. Move Mongo calls in submit_workflow and segment_concat to asyncio.to_thread
6. Load test locally: 4 renders + 3 song picks at once; watch RSS, /health latency, all jobs finish

## Reason

Code read + 2026-12-07 run: trims run outside the job lanes (2 trims at ~600% CPU each), segment encodes ~2 GB ffmpeg RSS each, Demucs ~4.5 cores and 2 GB per song pick, and only FFmpegEngine._run passes -threads (trims, caption burn, compositor, finish do not). Queues are unbounded in memory. The only busy response is caption-preview 429. Sync Mongo calls in submit_workflow and segment_concat run on the event loop, so a Mongo stall freezes /health and polling.

## Related files

app/core/,app/services/clip_trim.py,app/services/job_service.py,app/processors/ffmpeg/ffmpeg_engine.py,app/processors/lyrics/caption_style_renderer.py,app/processors/lyrics/effects/compositor.py,app/pipeline/stitch_pipeline.py,app/processors/audio/separator.py,app/api/,tests/

## Acceptance criteria

Load test of 4 renders + 3 song reads at once: no OOM, /health answers under 1s throughout, every job completes; with MAX_PENDING_JOBS set, the next submit gets 503 + Retry-After; single-render times within 10% of baseline

## Test steps

—

## Thread
2026-12-07T15:21:51+05:30 aquib N: created ticket, status: - -> open
2026-12-07T15:22:04+05:30 aquib N: Correction to Files: Demucs lives in app/processors/lyrics/separator.py, not app/processors/audio/separator.py.
2026-12-08T11:54:40+05:30 aquib N: linked decision D-125 (Load limits stay in-process (semaphore + pending-job counter + caller retry), no Pub/Sub, until the video service scales horizontally)
2026-12-08T11:54:44+05:30 aquib N: D-125: these limits are deliberately in-process. Put a '# D-125: per-process, replace before scaling out' comment on heavy_gate, the MAX_PENDING_JOBS counter and preview_slot, so a grep for D-125 finds every one when we scale horizontally.
2026-12-08T11:55:04+05:30 aquib N: status: open -> approved
2026-12-08T12:02:20+05:30 aquib N: Code done, uncommitted. Gate lives in media_timeout.run (every ffmpeg already goes through it): HEAVY_SLOTS (default cpus/1.3 → 3 on 4 vCPU), nice -n 10, reentrant per thread; Demucs in-process + subprocess take a slot. -threads added to trims, caption burn, compositor, finish; FFMPEG_THREADS default now round(cpus*1.5/slots) → 2 on prod (segment encode was 1). MAX_PENDING_JOBS (default 0 = off) counts live jobs + song reads/transcriptions in flight → 503 Retry-After: 30. submit_workflow async; Mongo claim/create/get and segment lookups in asyncio.to_thread. Not done yet: the 4-renders + 3-reads load test.
2026-12-28T12:59:06+05:30 aquib N: Built on feat/batch-6-lyrics, not committed: with MAX_PENDING_JOBS on, a full server also refused the music backend's 60 s re-asks for songs it was already reading, and the ask that fetches a finished result. Now only new songs get 503 (song-read, lyric-transcription, lyric-alignment). A cancelled alignment waiting for a slot is skipped. MAX_PENDING_JOBS is still off by default. Known gap: the Whisper fallback does not take a heavy slot.
2026-12-28T14:58:07+05:30 aquib N: Committed ef874fd on feat/batch-6-lyrics, not pushed: a full server still answers for songs it already took. The 4 renders + 3 reads load test is still not done.
