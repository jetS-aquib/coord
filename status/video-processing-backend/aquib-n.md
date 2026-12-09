# video-processing-backend — aquib N

- **Current task:** JET-532 done, uncommitted, handed back for review (empty lyrics window -> header-only ASS, no-caption render; failed jobs print traceback; 768 tests pass). JET-511 committed (dc93257).
- **Status:** waiting on human
- **Blockers:** the board does not sync from this machine — `coord sync` push fails with `remote: error: inflate: data stream error`. Everything else: JET-232, JET-233, JET-222, JET-219, JET-215 and JET-212 are with the requester; JET-199/200/201/203 are ours to close with `coord ok`
- **Last updated:** 2026-12-09T18:12:00+05:30

## Handoff notes

<!-- newest first: add a new "### <timestamp>" block on top; what was done, what's next -->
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

### 2026-12-07T13:18:17+05:30

Session ended while on JET-362. Touched: i-was-doing-some-cozy-firefly.md. Nothing committed. (written automatically — no one said what is next)

### 2026-12-04T16:58:17+05:30

Session ended while on JET-362. Touched: README.md. Nothing committed. (written automatically — no one said what is next)

### 2026-12-04T16:47:29+05:30

Session ended while on JET-362. Touched: README.md. Nothing committed. (written automatically — no one said what is next)

### 2026-11-26T18:30:00+05:30

JET-473: cause was the transcript pieces coming back in Bengali script, so the (good, Devanagari) sheet failed the 50% match veto and the Bengali transcript shipped. Fixed in gemini_transcriber.py (Indic scripts read as Devanagari for matching, other-script transcript cannot veto, language from main script, prompt), TRANSCRIPT_VERSION 11 / READ_VERSION 13. Uncommitted. Next: dev fills Test steps + coord review, commit, deploy; check a real Bengali song when one turns up.

### 2026-11-25T16:00:00+05:30

JET-442/443 built from JET-441's staging numbers (4 songs at once: 16-17 min each, 15 failed downloads; thread starvation on one global lock). Re-asks join in-flight work, per-song lock, Demucs/Whisper gates, own download executor, whole-mix read before Demucs, cache volumes (D-105). Demucs in-process on all vCPUs, preloaded (D-106). Pieces-from-mix measured and rejected (Lutt Putt 0.72 -> 0.57). Fixed lyric_eval.py for JET-329. Next: commit, deploy, upload 3-4 songs at once, run read_perf_report; if Demucs is still the pain, an ONNX vocals model is the next request.

### 2026-11-25T15:34:11+05:30

Session ended while on JET-362. Touched: app/processors/lyrics/separator.py. Nothing committed. (written automatically — no one said what is next)

### 2026-11-25T12:58:27+05:30

Session ended while on JET-362. Touched: lets-do-an-optimisation-woolly-hanrahan.md, staging-logs-only.md, MEMORY.md, app/processors/lyrics/lyric_extractor.py, scripts/read_perf_report.py, tests/test_read_perf.py. Nothing committed. (written automatically — no one said what is next)

### 2026-11-25T00:00:00+05:30

Song-read latency (8-9 min on staging). Planned the optimisation, then, at the dev's direction, built logs only (JET-441, uncommitted, 734 tests pass): [READ-PERF] per read, [GEMINI-CALL], [DEMUCS], [LOCK], [BOOT-CONFIG], scripts/read_perf_report.py. Filed JET-442 (per-song lock, whole-mix at t=0, volumes, stem cache), JET-443 (Demucs off the read path or an ONNX vocals model, eval-gated on JET-270), JET-444 (Whisper fallback). Staging is 4 vCPU / 16 GB, not 2/4. Next: commit, deploy, upload 3-5 songs, run the report; the numbers decide the order of 442-444.

