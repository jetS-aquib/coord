# video-processing-backend — aquib N

- **Current task:** JET-579 done, uncommitted, handed back for review (POST /api/v1/video-fetch, yt-dlp; 798 tests pass). JET-577 committed 808ec52, JET-561 committed 21cc5d2; both waiting on staging checks.
- **Status:** waiting on human
- **Blockers:** the board does not sync from this machine — `coord sync` push fails with `remote: error: inflate: data stream error`. Everything else: JET-232, JET-233, JET-222, JET-219, JET-215 and JET-212 are with the requester; JET-199/200/201/203 are ours to close with `coord ok`
- **Last updated:** 2026-12-18T17:40:00+05:30

## Handoff notes

<!-- newest first: add a new "### <timestamp>" block on top; what was done, what's next -->
### 2026-12-18T17:40:00+05:30

JET-579: app/services/video_fetch.py, routes/video_fetch.py and schemas/video_fetch.py. yt-dlp runs as a subprocess (killable), deno via pip. Only https://www.youtube.com/watch?v=<id> is accepted, with a probe before downloading (10 min, public only), ≤720p mp4, ≤200 MB, upload to <prefix>/references/<uuid>.mp4. FETCH_SLOTS=1, 503 past FETCH_MAX_PENDING=2; no heavy slot (network work). Contract video-fetch.md. Checked against real YouTube locally except the GCS upload. Next: rebuild the image, run on staging, and watch for YouTube's bot check (shows as 502).

### 2026-12-18T15:40:00+05:30

JET-577: new app/services/video_analysis.py, routes/video_analysis.py and schemas/video_analysis.py, a port of analyzeVideo.ts. Passes go through the JET-511 heavy gate plus an ANALYSIS_SLOTS sub-cap (default HEAVY_SLOTS-1), with a 503 past ANALYSIS_MAX_PENDING (default 2); see D-144. The caption-preview background encode is now gated too. Contract video-analysis.md written and registered. The script's cuts.hard undercounts (pts_time printed twice); ours is correct. Next: requester checks on staging, then commit; JET-572 wires the Node side.

### 2026-12-17T19:45:00+05:30

JET-561: new app/services/vocal_stem.py. LyricExtractor uploads the Demucs stem (128k MP3) to GCS `<prefix>/vocals/<mix sha256>.mp3` whenever separation runs. Song-read looks it up on a cache miss, stores the unsigned URL in the read cache, and signs it per answer as `vocals_url` (absent when there is none). Contract video-song-read.md updated. Next: requester verifies on staging (needs USE_VOCAL_SEPARATION on), then commit. One flaky failure in the first full run (test_a_captionless_stitch_is_not_refused); it passed on the next two runs.

### 2026-12-14T16:45:36+05:30

Session ended while on JET-537. Touched: tests/test_single_clip.py, video-stitching.md, JET-537-accept-a-single-clip-on-the-three-single.md. Nothing committed. (written automatically — no one said what is next)

### 2026-12-14T16:43:25+05:30

Session ended while on JET-537. Touched: tests/test_single_clip.py, video-stitching.md, JET-537-accept-a-single-clip-on-the-three-single.md. Nothing committed. (written automatically — no one said what is next)

### 2026-12-14T16:08:19+05:30

Session ended while on JET-537. Touched: tests/test_single_clip.py, video-stitching.md, JET-537-accept-a-single-clip-on-the-three-single.md. Nothing committed. (written automatically — no one said what is next)

### 2026-12-14T13:13:52+05:30

Session ended while on JET-537. Touched: tests/test_single_clip.py, video-stitching.md, JET-537-accept-a-single-clip-on-the-three-single.md. Nothing committed. (written automatically — no one said what is next)

### 2026-12-14T13:30:00+05:30

JET-537: BaseJobRequest.clips min_length 1 (Segment* keep 2); get_ordered_clips needs 1; _run_impl skips similarity/transition at 1 clip; engine loads no transition plan at 1 clip. Builder already handled one input (xfade loop runs 0 times). New tests/test_single_clip.py; 'One clip' section in contracts/video-stitching.md. Next: commit go; music side JET-535 can then send one clip.

### 2026-12-09T18:12:00+05:30

JET-532: 'No captions found' raise removed at caption_style_renderer._render_ass_impl and both ffmpeg_engine ASS builders; empty SRT writes a header-only ASS so every pipeline burns nothing. Plain-SRT classic and complex-overlay styles (fire etc.) take the ASS path when empty. job_service prints `[JOB id] failed` + traceback. New tests/test_empty_caption_window.py. Next: commit go, then Resume mvr_1796816580438_d0fd62c8 in iris.

### 2026-12-08T12:30:00+05:30

Committed 509/510/514 + eval scorer on staging (d148094..cd8b252, not pushed). JET-511 code done, uncommitted: gate + nice in media_timeout.run, Demucs takes a slot, -threads on trims/burn/compositor/finish, MAX_PENDING_JOBS (off by default) -> 503 Retry-After 30, submit_workflow async with Mongo in to_thread, new tests/test_load_limits.py. Next: commit go, load test (4 renders + 3 song picks), then JET-512 on music side before turning the cap on.

### 2026-12-07T17:20:00+05:30

JET-509/510/514 code done, uncommitted. 514: _pin picks lines by evidence (repeated openings no longer stolen), unheard lines fit between neighbours, captions keep lines whole. Eval fixed (difflib mis-anchored on choruses) and passes; lutt-putt line_recall dip is Gemini drift (HEAD scores the same today). JET-473 follow-up: stray Indic letter no longer flips language. Cache bumped TRANSCRIPT 12 / READ 14. Next: dev commits; bump music backend SONG_READ_CACHE_V1 to 10 (renderOrchestratorV1.ts:4551); render GmjHindi-Song3 to check sync.

### 2026-12-07T16:58:03+05:30

Session ended. Touched: app/processors/lyrics/gemini_transcriber.py, tests/test_gemini_transcriber.py. Nothing committed. (written automatically — no one said what is next)

### 2026-12-07T15:45:00+05:30

Measured a full 2:15 render on the emulator against local backends (M5): total 396s, stitch 72s = segments 24s x2 in parallel (download+trim 13-14s, encode 6s) + concat 44.6s (ass_generation 9.4s + spark burn 32.1s with 353,002 ASS events). Song pick = Demucs 31s at ~4.5 cores (Gemini 64s is network). Filed JET-509 (config hardening + trim label), JET-510 (caption event count), JET-511 (heavy-work gate + 503 cap), JET-512 (music retries 503 on submit), JET-513 (fold trims into segment encode); measurement noted on JET-443. Suggested order: 509, 510, 443, 511+512, 513. No code changed. Next: dev approves, then start JET-509.

