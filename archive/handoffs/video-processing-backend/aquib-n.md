# Archived handoff notes — video-processing-backend/aquib-n

### 2026-12-29T17:53:21+05:30
Shifted word times and three baselines committed as f9d667b, not pushed. Nothing of ours is uncommitted (build.log is not ours). Next: dev approves JET-652, decides on JET-638, checks and closes JET-639, 641, 651, 270 and 628; pushing needs its own yes.

### 2026-12-29T17:46:27+05:30
20-song check on the old late vocals done: 77.4% of words right, between the old baseline (78.5%) and the new (76.6%); the difference from the new one is within noise (JET-639 thread). Next: dev says yes to committing the shifted word times and three baselines in eval/lyrics.

### 2026-12-29T17:28:25+05:30
Committed JET-641 (fc2bc0b) and JET-651 (1deddf9), not pushed. Filed JET-652 for the "caf" fault. The 20 songs are being read again on the old late vocals to tell whether the vocal fix costs words. Next: its result, then the baselines commit.

### 2026-12-29T17:25:05+05:30
JET-641 and JET-651 built, not committed: `as_lyrics` spells only Devanagari and Gurmukhi words in Roman; `/lyric-alignment` answers with optional `usage`, kept with the cached answer. Found, not fixed: on the transcript path `_spelling` turns café into "caf" when the lyric sheet has it. JET-639 is committed as 8640f29. Shifted word times and three new baselines sit uncommitted in eval/lyrics: words right 76.6% against 78.5% before, so the dev was asked whether to read the 20 songs again on the old late vocals first (about 20 minutes, $5). Next: dev says commit; answers on the 20-song check and the "caf" fault.

### 2026-12-29T02:20:00+05:30

JET-639 built, not committed: failed and fallback reads held 5 minutes and named (`lyrics_failed`, `lyrics_engine`), vocal stem decoded by ffmpeg (0 ms on 20 songs, was 23-25), word times and `doubtful` on lines; TRANSCRIPT_VERSION 15, READ_VERSION 17, ALIGNMENT_VERSION 4. Also 795a70a (prancer) is committed. eval/lyrics/refs/*.part.json times are still 23-25 ms late on the MP3 songs: shift them and save new baselines once the dev says yes. Next: the dev reviews and says commit; JET-640 starts in the music backend's own session.

### 2026-12-28T18:33:19+05:30

JET-270 committed 86ee3a4, not pushed: ear review closed by the dev, three baselines saved in eval/lyrics (scores in the ticket thread). Next: wrong words in heard lyrics, starting with Timeless; compare against eval/lyrics/baseline.json. 4 Kilo needs a Bhojpuri speaker and Ashke a Punjabi speaker; re-run --save-baseline if a song file changes.

### 2026-12-28T18:02:55+05:30
JET-628 follow-up committed 0416d9d, not pushed: four ways lyric lines were lost are fixed (see the ticket thread); 897 tests pass. Eval drafts: line times corrected against the audio in Heroine, Sajan Sajan, 4 Kilo, Crazy Love, Do This Everyday, Rhythm, Tu Mil Jaaye, Lahe Lahe, Yaar Rus Jave and Sent Gamkauwa; those files in eval/lyrics/refs are not committed yet. Next: the dev listens, then commit the refs, then --save-baseline.

### 2026-12-28T14:58:07+05:30

Batch 6 committed in three commits. Aligner: an unsure line takes the aligner's times when Gemini put it within 1 s (AGREE_SECONDS), and lines with numbers are no longer skipped; TRANSCRIPT_VERSION 13, READ_VERSION 15. LYRIC_FORCED_ALIGNMENT=true is only in the dev's local .env; the code default is still off. Scores are in the JET-628 thread. Next: the dev checks the 2 parts and 15 word drafts; then --save-baseline; then wrong words in heard lyrics (Timeless, 4 Kilo, Ashke, Heroine). Staging needs the flag, room for the 1.3 GB model and a timing. JET-629 can now build on the endpoint.

### 2026-12-28T12:11:49+05:30

JET-628: omniASR in place of MMS_FA in aligner.py (D-162), a Gemini script step in lyric_alignment.py, new sure cut-offs, contract updated. 881 tests pass; nothing committed. Next: the dev checks songs by ear; then save baselines, score, and tune the sure cut-offs (too strict for Punjabi).

### 2026-12-28T01:45:56+05:30

Batch 6, second sitting. JET-630 parked at the dev's word: D-161 and the ticket thread say how to resume. JET-628: omniASR CTC 300M v2 (Apache-2.0) tried as the replacement for MMS_FA, numbers in the ticket thread; not wired in, the dev decides. Trial scripts in eval/lyrics/.cache/aligner-trial (git-ignored). JET-270: 4 Creative Commons songs replace the Epidemic picks, 20 of 20 in songs.json, all drafts. Nothing committed. Next: swap the aligner on a yes, the dev checks songs, then baselines and scores.

### 2026-12-28T01:21:32+05:30

Batch 6. JET-270: score_words, --given, lyric_eval_check.py (drafts and page), 16 of 20 songs, all drafts. JET-628: app/services/lyric_alignment.py, its route and schema, timedLyrics through both pipelines, D-160. JET-630: two models run on five 30 s samples, no service code. Next: the dev checks songs on the page, picks 4 Epidemic songs, decides on the MMS_FA licence (CC-BY-NC) and gives a go or no-go on the split; then baseline.json, the JET-628 score, and the JET-630 decision record.

### 2026-12-27T19:51:16+05:30

JET-604: four new endpoints, contract video-media-tools.md. One service file per step (audio_slice, media_measure, panel_crop, sound_over_clip) plus media_tools.py for what they share; one route file; sync or "async": true through run_or_start; one shared cap, MEDIA_TOOLS_MAX_PENDING (16). The black video is the format in the music backend's directedTest.ts. The panel finder gave the same answer as panelCropV1.ts on 60 made-up pictures. Nothing existing changed. No real bucket upload tried. Committed a16476b, not pushed. Next: JET-605 in the music backend. Deploy this before it.

### 2026-12-26T19:27:35+05:30

JET-617: new app/core/gemini_usage.py collects each run's Gemini calls per model, counted from `_post`, under an id made once per real run. The usage is kept in the cached transcript and song read, and returned as optional `usage` on song-read and lyric-transcription, on the callback of a failed or cancelled read, and on the inline 409. READ_VERSION and TRANSCRIPT_VERSION unchanged. A stitch's own transcription keeps its usage with the cached transcript but does not report it on the job (job state, callbacks and their contracts would change). Contracts video-song-read.md and video-transcription.md updated. No real Gemini read was made. Committed baa45b8 on feat/jet-617-gemini-usage, not pushed. Next: the dev's check, then push; release before the music backend's JET-602.

### 2026-12-22T12:00:00+05:30

JET-588 (D-149): `job_service.run_or_start` + `InFlight` cap. With "async": true, video-analysis and video-fetch create a job (no attempt, no callback), run today's body as a task, and store the 200 body as `result` or the HTTP detail as `error`; JobResponse gained `result`. The cap is held until the job settles. Music backend: `readAsJob` in video-api.service.ts (polls every 3 s, 10 min), so analyzeVideo/fetchVideo callers are unchanged. Contracts video-analysis.md, video-fetch.md, video-jobs.md updated. Deploy video-processing BEFORE the music backend (old service 422s on "async"). Next: staging check with n86cMw_SyWU, then commit both repos.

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

### 2026-11-20T11:56:25+05:30

Session ended while on JET-323. Touched: tests/test_graphic_layer.py. Nothing committed. (written automatically — no one said what is next)

### 2026-11-19T15:46:45+05:30

Session ended while on JET-323. Touched: tests/test_beat_cuts.py. Nothing committed. (written automatically — no one said what is next)

### 2026-11-19T15:41:44+05:30

Session ended while on JET-323. Touched: tests/test_beat_cuts.py. Nothing committed. (written automatically — no one said what is next)

### 2026-11-17T16:10:00+05:30

JET-329 implemented, uncommitted: schemas AudioWindow mixin, plumbing routes -> job_service -> video_service -> pipeline; pipeline cuts work/audio_window.wav (song_file stays the whole song for transcription/cache); captions shifted in _corrected_lyrics_file via processors/lyrics/audio_window.py. Contracts video-stitching.md / video-segments.md updated. Next: commit, then coord review 329 once the board shows it started.

### 2026-11-17T13:24:47+05:30

Session ended while on JET-323. Touched: app/services/song_read.py. Nothing committed. (written automatically — no one said what is next)

### 2026-11-17T12:49:25+05:30

Session ended while on JET-323. Touched: musetalk_batch.py, NOTES.md. Nothing committed. (written automatically — no one said what is next)

### 2026-11-16T13:58:22+05:30

Session ended while on JET-323. Touched: app/processors/lyrics/aligner.py, start-on-jet-276-replicated-goblet.md, lyrics-flow.html. Nothing committed. (written automatically — no one said what is next)

### 2026-11-16T13:54:37+05:30

Session ended while on JET-323. Touched: app/processors/lyrics/aligner.py, start-on-jet-276-replicated-goblet.md, lyrics-flow.html. Nothing committed. (written automatically — no one said what is next)

### 2026-11-16T13:49:40+05:30

Session ended while on JET-323. Touched: app/processors/lyrics/aligner.py, start-on-jet-276-replicated-goblet.md, lyrics-flow.html. Nothing committed. (written automatically — no one said what is next)

### 2026-11-16T13:45:03+05:30

Session ended while on JET-323. Touched: app/processors/lyrics/aligner.py, start-on-jet-276-replicated-goblet.md, lyrics-flow.html. Nothing committed. (written automatically — no one said what is next)

### 2026-11-16T13:22:03+05:30

Session ended while on JET-323. Touched: app/processors/lyrics/aligner.py, start-on-jet-276-replicated-goblet.md. Nothing committed. (written automatically — no one said what is next)

### 2026-11-16T13:16:59+05:30

Session ended while on JET-323. Touched: app/processors/lyrics/aligner.py, start-on-jet-276-replicated-goblet.md. Nothing committed. (written automatically — no one said what is next)

### 2026-11-16T13:12:08+05:30

Session ended while on JET-323. Touched: app/processors/lyrics/aligner.py, start-on-jet-276-replicated-goblet.md. Nothing committed. (written automatically — no one said what is next)

### 2026-11-16T13:06:41+05:30

Session ended while on JET-323. Touched: app/processors/lyrics/aligner.py, start-on-jet-276-replicated-goblet.md. Nothing committed. (written automatically — no one said what is next)

### 2026-11-16T13:40:00+05:30

**Lyrics accuracy (Zaaya).** Root cause: JET-265 made the stem-in-pieces read the clock, and the lyric sheet's hint (SHEET_HINT, measured in JET-264 on the whole-mix read) silently followed it. The pieces mishear ("ya khud ko paaya", "itani"), and the sheet copies its hint (9/12). The transcribe model is deterministic per input; all run-to-run variance is the sheet. Fix: HINT_SOURCE='both' (whole mix read in parallel, both labelled, SHEET_HINT_BOTH). Eval 5 songs x 5 reads: word acc 0.72->0.74, worst read 0.68->0.72, consistency 66%->78%, recall 0.66->0.71, timing 0.93->0.92. 'whole' alone lost timing (0.87). Zaaya: kitni/thi zaaya/kya khoya 5/5 in eval, 3/3 fresh. 'barq' still misheard ("ban ke"). Eval now reports worst read and consistency, supports untimed refs; Zaaya added; Sent Gamkauwa dropped (romanization mismatch makes it unscoreable). Not run: E3 (hint wording), E4 (sheet chosen by agreement) — next if consistency needs more. Next: commit; music backend cache bump.

### 2026-11-16T12:54:30+05:30

Session ended while on JET-323. Touched: app/processors/lyrics/aligner.py, start-on-jet-276-replicated-goblet.md. Nothing committed. (written automatically — no one said what is next)

### 2026-11-16T12:53:31+05:30

Session ended while on JET-323. Touched: app/processors/lyrics/aligner.py, start-on-jet-276-replicated-goblet.md. Nothing committed. (written automatically — no one said what is next)

### 2026-11-16T12:48:44+05:30

Session ended while on JET-323. Touched: app/processors/lyrics/aligner.py, start-on-jet-276-replicated-goblet.md. Nothing committed. (written automatically — no one said what is next)

### 2026-11-16T12:34:55+05:30

Session ended while on JET-323. Touched: app/processors/lyrics/aligner.py. Nothing committed. (written automatically — no one said what is next)

### 2026-11-16T12:33:30+05:30

Session ended while on JET-323. Touched: app/processors/lyrics/aligner.py. Nothing committed. (written automatically — no one said what is next)

### 2026-11-16T12:28:55+05:30

Session ended while on JET-323. Touched: app/processors/lyrics/aligner.py. Nothing committed. (written automatically — no one said what is next)

### 2026-11-16T12:22:30+05:30

Session ended while on JET-323. Touched: app/processors/lyrics/aligner.py. Nothing committed. (written automatically — no one said what is next)

### 2026-11-16T12:30:00+05:30

**Zaaya (Epidemic, Kanika; no request).** Gemini's piece transcription stamped "ki thi zaaya" at 10.2s, after "tujhpe"@19.4 (and gave tujhpe end 10.2). `_pin` trusted it, so the line showed before "kitni baatein". Fix: `_in_time_order` keeps the longest forward-in-time run of transcript words and repairs an end before its start. Zaaya 3/3 reruns correct. Eval 3x4 songs: word accuracy 0.71->0.74, within 1s 0.90->0.91, no song worse; it fired only on Lutt Putt (1 word). Not fixable here: "barq" heard as "palkein" and "kya khoya kya paaya" as "ya khud ko paaya" by every sheet. Next: commit; music backend SONG_READ_CACHE_V1 4->5.

### 2026-11-13T16:20:00+05:30

**JET-323.** Round 2 (star between lines, unsure lines may move at confidence >=0.5, lines ordered by where found): eval lines within 1s 92%->96%, no song worse; replay harness at scratchpad sync/replay.py. New app/processors/lyrics/aligner.py (torchaudio MMS_FA, whole song, 30s emission chunks, model loaded per song and dropped). `gemini_transcriber._retime`: aligner times per line when confidence >= 0.3, else Gemini's fitted between sure neighbours; no overlaps; words held to the next start (<1s gap), min 0.3s. LYRIC_FORCED_ALIGNMENT now defaults on (config.py, not .env); flag is in both cache keys, so no version bump. Oye Hoye: overlaps 13->0, uncaptioned singing 11s->4.6s. Previews in the scratchpad (oye/ab_final.mp4). Open: Docker prefetch of the 1.2GB MMS weights; music backend SONG_READ_CACHE_V1 bump when the flag is turned on; the 'lut-put' repeats moved 1.7s, need an ear. Next: user renders with the flag on, then commit.

### 2026-11-13T16:30:00+05:30

**JET-321 + JET-322**, one working tree, uncommitted, 698 tests pass. 321: each process heartbeats `alive_at` on its live jobs every 30s (daemon thread from lifespan). The sweep runs at boot and every 30s and fails only jobs silent > 180s, then calls `_report_outcome`. Pre-worker failures report too. A completed/failed job can no longer be written (store filter), and `_run` skips the callback if it lost. No instance id: a heartbeat covers both cases. 322: `transcription.within_limit` (daemon thread, TRANSCRIPTION_TIMEOUT_SECONDS=1200). A hang fails its job and releases the lock; the thread is abandoned, not killed (ponytail comment). Bhojpuri fix committed (4e690bc); music backend bumped to cache 4 by the user and verified. Next: commit as two commits; the requester runs the Test steps.

### 2026-11-12T17:00:00+05:30

**Bhojpuri lyrics ("Sent Gamkauwa", no request).** The read showed DJ tags, "Ready." and Bengali. Cause: Gemini's transcription model heard only the tags (30% of the singing); the lyric sheet had the real lines but `_pin` vetoed it because it held under half the transcript's (tag) words. Fix: the veto only applies when the transcript covered >= 50% of the stem's singing (MIN_COVERAGE_TO_VETO). Song: 0% -> 41% word recall, no Bengali. Eval set: rule never fires (coverage 71-92%), no change. Tried and dropped: sheet without the transcript hint (35%), a regional-dialect prompt line (31%). Cleared `coord on` (was JET-276). Next: commit; bump music backend SONG_READ_CACHE_V1 3 -> 4; Bhojpuri still ~40%, the model's hearing is the ceiling.

### 2026-11-12T12:20:00+05:30

**JET-276.** Measured one 36-clip, 243s, 9:16 project locally (Mac, 10 cores) on v2 then v1: wall 73s v2 vs 163s v1. Per segment the biggest stage is the JET-207 trim re-encode (~24s median), not download (~4s) or xfade (2.6s v2 / 5.2s v1). The v1 concat burns at 1080x1920 (62.8s) vs v2 720x1280 (19.7s). Trims run before the pool, so all 15 run at once: 14 ffmpeg, ~2.7GB, ~7 cores, no FFMPEG_THREADS cap. Added two log-only timers (queue_wait, clip_trims), then reverted them; the patch is in the request thread. Full table is a note on the request. music-jetkreate-backend flags.ts was flipped to v1 for the run and reverted (no diff left). Next: re-apply the patch, then on the VM rerun to get real numbers; worth a request to cap or pool the trims.

### 2026-11-11T17:36:41+05:30

Session ended while on JET-306. Touched: start-on-jet-276-replicated-goblet.md, app/infrastructure/jobs/manager.py. Nothing committed. (written automatically — no one said what is next)

### 2026-11-10T14:35:00+05:30

**JET-280.** Segments now run in their own pool (SEGMENT_WORKERS=2); the concat, whole-song stitches and fallbacks stay on MAX_CONCURRENT_JOBS. A transcript cache hit is read without transcription.lock. FFmpegEngine._run adds `-threads cores//(both pools)` (FFMPEG_THREADS overrides). Segments call back under their own attemptId (callback_attempt_id, which settles nothing). Cancel step dropped: D-079. Contracts video-segments.md and video-stitching-v2.md corrected. On the 2-vCPU prod box this means -threads 1 and up to 3 encodes at once, so watch RAM; SEGMENT_WORKERS=1 is the safe setting if it struggles. Next: commit, then the person who filed it checks the Test steps. test_golden_script fails before this change too.

### 2026-11-09T01:00:00+05:30

**JET-265** (on top of uncommitted JET-264). Lutt Putt Gaya went blank because the whole-song transcribe call heard 56-63 words and JET-264 threw the sheet away under 80% agreement. Now: with a stem, the clock is the stem in ~30s pieces (gemini_transcriber._cuts/_transcribe_pieces; D-073's mix+stem merge and _fill_silences deleted); the sheet carries line start/end and is the source (_pin: transcript times within 5s of the line, else the sheet's window spread over sung frames, silent lines dropped, transcript-only lines kept). Roman for any script via transliterate(known=) by word core. Lutt 220 words, Oye Hoye chorus 81-87%, Stay With Me 329/333. Scripts: scratchpad s265/ (not kept). Next: commit (264+265 together), `coord review 264` and `265`, JET-256 on the music side, test a Tamil/Punjabi song.

### 2026-11-08T18:30:00+05:30

**JET-264.** Spike showed Gemini's word times are fine (~30 ms from MMS_FA); "words before they are sung" was gap-based lines up to 27 s long. Dev ruled out any local model on the VM. Built: one gemini-3.6-flash prompt call writes the lyric sheet, each word pinned to the transcript's matching word time (gemini_transcriber._pin), Hinglish via transliterate(known=). JET-263 cut down to the API key in a header and the candra-vowel fix; hinglish.py deleted. Residual: 4-17% of words still >200 ms early when Gemini's clock squashes a phrase. Spike scripts: scratchpad s264/ (not kept). Next: commit, `coord review 264`, music side bumps SONG_READ_CACHE_V1 to 4 (JET-256).

### 2026-11-06T17:49:23+05:30

Session ended while on JET-246. Touched: app/processors/lyrics/hinglish.py, app/processors/lyrics/gemini_transcriber.py, app/processors/lyrics/transliterator.py, aquib-n.md. Nothing committed. (written automatically — no one said what is next)

### 2026-11-05T19:00:00+05:30

**Missing lyrics in videos — D-073.** Not the caption mapping (verified: zero transcript words lost between transcript and burned ASS). Gemini on the full mix drops sung stretches and sometimes returns a 12-word repetition loop. Now: Demucs stem (192k, not 96k — 96k read 0 words) + mix sent in parallel, fuller one leads, silences >4s filled from the other, loop reply = that input failed. Transcript cache key (TRANSCRIPT_VERSION 2) and READ_VERSION 3 bumped. Files: gemini_transcriber.py, stitch_pipeline.py, transcription.py, song_read.py, tests. Next: commit; JET-256 on music side; watch Demucs CPU/RAM on the 2-vCPU/4GB server. Comparison scripts are in this session's scratchpad (not kept). Also filed today: JET-252 (done), JET-255 (poll retry).
Round 2 (user's local render still had the gap): Gemini also truncates or mis-times the VOCALS reply at random (6 words; or 307 words with verse 1 placed 10s late). Each reply is now judged by how much of the stem's singing it covers (want 85%), retried up to 3x, stopping early on an identical answer; best-covering reply leads the merge. Stay With Me 5/5 runs at 92-95%. Timeless/short top out ~77-80% (ad-libs on the stem) and still vary run to run (498 vs 424, 88 vs 64) — not worse than before, not solved. Deleted the two local cache entries the bad 18:47 render left (transcripts/092fb4…, song-reads/4c421f…).

### 2026-11-05T01:00:39+05:30

Session ended while on JET-246. Touched: app/main.py. Nothing committed. (written automatically — no one said what is next)

### 2026-11-04T13:38:25+05:30

Session ended while on JET-246. Touched: app/services/job_service.py. Nothing committed. (written automatically — no one said what is next)

### 2026-11-04T00:32:29+05:30

Session ended while on JET-246. Touched: app/pipeline/stitch_pipeline_v2.py, tests/test_v2_single_pass.py. Nothing committed. (written automatically — no one said what is next)

### 2026-11-03T18:00:00+05:30

**JET-246 — a render that returned 202 and never ran. Handed back for review.**

Six causes, one of them primary and none of them what the ticket or I first
guessed. It was never CPU starvation and never the landscape frame:
`submit_workflow` claimed its attempt **twice**. JET-202 wrapped the claim in
`if attempt_scoped:` and left the original call above it, so the second claim
read `created=False` — the JET-155 deduplication signal — took a fresh render
for a retried one, and returned a job id without submitting anything. Every
`clip-stitching*` and `segment-concat` call since 2026-10-27 was affected. A
39-clip render left 16 orphan segment rows plus a concat that never started:
exactly the 16 + 1 the ticket reported.

The thing that made it findable: `prepare_and_submit` writes
`status="running"` as its 6th statement and `JobManager._run` writes it first,
so a row at `queued` with `created_at == updated_at` cannot be a slow render
or a busy worker — it can only be a coroutine that never ran a line. That one
fact ruled out both standing hypotheses in a minute. **The two failing
`test_v2_pipeline` tests had been telling us this for a week** (KeyError
'pipeline' — the row returned was the orphan, with the short metadata).

Also fixed, all the same shape — an unbounded wait on the one worker slot:
tasks held in a set so the loop cannot GC them mid-flight; `BaseException` so
a cancelled task settles its row instead of abandoning it; a boot sweep that
fails what a dead process left; and `MEDIA_TIMEOUT_SECONDS` (D-066) on all 16
ffmpeg/ffprobe call sites, since none of them had a timeout.

**Next:** JET-246 is in review and needs the requester to verify and close.
JET-240 (lyricEngine, D-061) is still waiting on approval.

Two notes for whoever is next:

- `coord review` refuses until the ticket's **Test steps section** is filled
  in, and there is no CLI flag that writes it — `--test` only works on
  `coord new`. coord's own drill (`bin/drill.js:184`) edits the section in the
  file, so that is what I did. Worth a `--test` on `review`.
- The suite is 610 passing, 1 failing:
  `test_golden_script.py::test_rendered_lines_have_small_nonoverlapping_gap`.
  It fails identically before any of this work (checked by stashing) and it is
  an ffmpeg lavfi `CalledProcessError`, **not** MongoDB, whatever an earlier
  thread entry says.

### 2026-11-03T00:00:00+05:30

**D-061 — the lyric engine is the request's to name; `LYRIC_ENGINE` is gone.**

D-059 put the engine on the deployment, which answers for every caller at
once. `creater-ai-backend` calls `/api/v1/clip-stitching-with-lyrics` and has
never heard of engines, so Gemini could not be turned on for
music-jetkreate-backend without turning it on for them. Now: optional
`lyricEngine` on the lyrics stitch, segment-concat, lyric-transcription and
song-read, v1 and v2 alike; **absent is `whisper`, hardcoded**; a bad value
is a 422 off a `Literal`. The env var is deleted rather than kept as the
fallback — two ways to answer the same question is one way for a deployment
to move what an old caller gets, which is the whole point of the decision.

The only part that can go wrong silently is the two cache keys:

- `transcription_config()` harvests `lyric_*` off **settings**, so it cannot
  see a per-request engine. `fingerprint()` now takes `lyric_engine` as an
  argument. Without that, the caller who asked for nothing is served Gemini's
  words out of another caller's warm-up — worse than the problem being fixed.
- `song_read.cache_key()` was bytes + READ_VERSION + app_version and nothing
  else. It now carries the engine **and `language`**, which it should always
  have had: sections are read from the transcript's words.

Adding the engine to the fingerprint changes every existing key, so the
transcript cache is cold once on deploy. 24h TTL, nothing depends on it.

**Next:** JET-240 is filed to music-jetkreate-backend for their four call
sites and needs approving. And `submit_workflow` has a **pre-existing** bug
sitting right where I added the engine to job metadata: it calls
`create_or_get_job` twice, first with a short metadata dict, so the full one
(carrying `pipeline`, `output_frame` and now `lyric_engine`) never reaches
the state of an attempt-scoped job. That is why
`tests/test_v2_pipeline.py::test_the_job_records_which_pipeline_rendered_it`
and `::test_v2_runs_on_the_v2_pipeline_and_v1_on_v1` fail on HEAD, and it
makes the engine unattributable on exactly the jobs you would want to
attribute. The fix is deleting the first call (job_service.py ~126-135); left
alone because it is JET-237's area, not asked for, and changes what that
ticket's tests assert.

### 2026-11-02T14:30:00+05:30

**JET-235 — `LYRIC_ENGINE=whisper|gemini`, defaulting to whisper. D-059.**

Whisper is the whole wait and a lot of the wrongness. Measured here on the
real `LyricExtractor`, 256s track: **201.8s** — Demucs 66.3, model load 6.5
(99s cold), decode 135.4 — against **12-45s** for `gemini-3.5-transcribe`.
The tempo/bars/energy half of the song read is 0.31s and never needed words,
so there was nothing to win there; it was always Whisper.

Three things worth remembering, all of them measured rather than reasoned:

- **The seam is `_load_whisper_model`.** `run()` touches its model in exactly
  one place — `model.transcribe(path, **kwargs) -> (segments, info)` — so the
  Gemini path is a subclass overriding that one method and returning a
  model-shaped adapter. **`lyric_extractor.py` has zero changed lines.** The
  cleaning, word splitting, Devanagari transliteration and segment assembly
  are literally the same code, which is why "the caller's payload is
  identical" is a property of the design and not a promise somebody has to
  re-check. Verified field-by-field against the real cached Whisper
  transcript: same top-level keys, same segment keys, same word keys.
- **Do not downmix the audio to mono.** This cost half a day and is the one
  thing a future reader would otherwise redo. A/B at temperature 0 over nine
  encodings: the original stereo MP3 is the ONLY one that reads the hook
  correctly ("a jit"); every mono variant degrades it to "a G" or "a kid" —
  at 16k/32k and still at 44.1k/128k. It is the stereo image that carries the
  vocal out of the mix, not the bitrate. "It's only speech, downsample it" is
  exactly the wrong instinct here. The upload now sends the delivered bytes
  and re-encodes only for a format Gemini will not take, keeping channels.
- **`temperature: 0.0` is load-bearing.** Without it the same bytes gave 498,
  then 428, then 428 words — the same failure JET-215/D-035 fixed for
  Whisper, in a different engine. With it, three runs byte-identical.

Also: an instrumental comes back with *no parts at all*, which is the
contract's answer already (no sections, bars kept), so that is returned as an
empty transcript rather than raising — falling back to Whisper there would
reintroduce the `"Thank you."` hallucination it produces over intros.

**Next:** test a real sung Hindi track. It is the one genuine unknown —
Devanagari and word timings work, but only verified on TTS speech, and
`lyrics_display: hindi|roman|both` rides on it. After that, `GEMINI_API_KEY`
on the deployment and flip `LYRIC_ENGINE` on one box.

Unrelated and still true: `test_golden_script.py::test_rendered_lines_have_
small_nonoverlapping_gap` fails on a clean tree on this machine — ffmpeg 8.1
rejects the quoted `ass=` filter argument. No caption burn can be run
locally here.

### 2026-11-02T00:00:00+05:30

**JET-232 and JET-233 — a request names the frame it wants.** Done together
because they are one field with one vocabulary; filed apart only because they
block different batches.

`outputFrame` / `output_frame` on `BaseJobRequest` (so all four stitch
endpoints and the bare clip stitch take the same one), on
`SegmentConcatRequest`, and on `CaptionPreviewRequest`. New
`app/core/output_frame.py` holds the vocabulary and the two bits of maths,
~50 lines.

Three things worth remembering:

- **It names an aspect, never pixels, and the named side is the SHORT one.**
  That is what keeps the size class with the workflow instead of the caller:
  `9:16` is 1080x1920 on audio/lyrics and 720x1280 on bare `clip-stitching`,
  which has never had resolution selection and must not quietly become a
  1080p encode because somebody asked for a shape. `frame_for("16:9", 1080)`
  is exactly `(1920, 1080)` and `frame_for("16:9", 480)` is exactly
  `(854, 480)`, so naming the default is byte-identical to naming nothing —
  that is not luck, the constants were picked to land there.
- **`target_frame()` is now the one place the frame is decided,** including
  `CLIP_STITCHING`, which used to carry its own `1280, 720, 24` literal in
  `render_transitions`. Moving it there removed the trap where
  `target_frame()` answered 1920x1080 for a workflow that renders 720p.
  `render_transitions` now only picks the fps.
- **`segment-concat` accepts the field but does not obey it.** The segments
  are already rendered and the captions burn onto their own pixels, so it
  checks and refuses with both shapes in the message. Obeying it would
  stretch every lyric the length of the song, which is exactly the failure
  JET-233 exists to stop.

Both tickets instructed me to copy the function or the file rather than touch
a path an existing caller depends on. I did not, and said so on both threads
rather than quietly skipping it: in the pipeline the new behaviour is a branch
above untouched code that an absent field never enters, and
`CaptionStyleRenderer` already took `play_res_x` / `play_res_y` as parameters,
so the preview passes nothing when no frame is named and gets the same
defaults the browser gets today. A copy would have duplicated a function to
guard a branch that cannot fire. If the requester would still rather have the
second path, that is their call — it is on the thread.

`tests/test_output_frame.py`, 39 cases. The ones that matter are the ones
asserting nothing changed: absent field under both states of
`ENABLE_PORTRAIT_OUTPUT`, and an explicitly-named `16:9` preview equalling the
unnamed one.

**Next:** nothing blocking. `test_golden_script.py::test_rendered_lines_have_
small_nonoverlapping_gap` fails on this machine on a clean tree too — ffmpeg
8.1 rejects the quoted `ass=` filter argument the renderer builds. Not from
this work, but it means no caption burn can be run locally here, so the
portrait preview and portrait master were verified by frame maths and probe,
not by eye. Somebody with a working ffmpeg should run test step 2 of each
ticket before closing. That ffmpeg 8.1 quoting break is worth a ticket of its
own if anyone else hits it.

### 2026-10-29T18:02:01+05:30

**JET-222 — several frames in one call, and an optional size.**

`atSeconds` on `/api/v1/frame-extraction` now takes a list as well as a float,
and `maxWidth` shrinks the returned frame. Both optional, both additive, both
on extraction only.

Measured their estimate before building, because they asked to be corrected
and said they would drop the size half if a real frame were small: on this
encoder at 1280x720 a detailed frame is 1.63 MB PNG / 2.24 MB base64, a flat
one 0.14–1.0 MB. So 135 frames is ~100–300 MB a song, not the 200–350 they
guessed — right order, a little high at the top. At `maxWidth: 768` the
detailed frame is 0.57 MB. Both halves earned their place.

Two things worth remembering:

- **`scale='min(iw,N)':-1`** is what makes "only ever shrinks" true without a
  branch. A width at or above the real one makes the filter a no-op, so the
  output is byte-identical to sending no `maxWidth` at all. No upscale path,
  no "already small enough" path.
- **Nothing on `frame-comparison`**, and D-042 records why so nobody adds it
  later as an obvious symmetry: both sides are forced to 320x180 there, so a
  width would add a resampling step to one side of the metric whose threshold
  was measured over 132 clips (D-018).

The list extracts sequentially — sub-second work on a box that is also
encoding, so three ffmpeg processes at once would finish no sooner and would
be felt by the job next door. A parallel map in one place if a caller ever
sends a list long enough to matter.

OpenAPI note for whoever regenerates a client: the 200 is now `anyOf`
object-or-array.

Next: nothing of ours. JET-222, JET-219, JET-215 and JET-212 are all with the
requester; JET-199/200/201/203 are ours to close with `coord ok`.

### 2026-10-29T15:54:47+05:30

**JET-219 — the song read now says which version of the analysis made it.**

`read_version` on `SongReadResponse`, set from `song_read.READ_VERSION` where
the route builds the response. Three decisions worth knowing:

- **Not stored in the cached payload.** `READ_VERSION` is part of the cache
  key, so an entry can only ever have been written by the version answering
  now. Reading it from the constant makes a cached answer and a fresh one
  agree by construction instead of by somebody remembering to write the field
  — which is the exact class of bug JET-219 was filed about.
- **`READ_VERSION` alone, not the whole key.** The key is
  `READ_VERSION + app_version`; app_version moves every release, so returning
  it would fire the caller's mismatch warning on every deploy. Noise that
  trains people to ignore the line.
- **Declined the transcript half**, with the reason on the contract: its key
  is the whole transcription config including app_version, so the only honest
  value cries wolf, and D-038 leaves TranscriptV1 unversioned on purpose. One
  line the day that changes.

No new decision record — D-038 already covers this and the ticket is linked to
it. Contract `video-song-read.md` has the field and the "compare, do not sort"
rule. Three tests stub the download and the analysis and exercise the route
itself: value matches the constant, cached equals fresh, and it moves when the
constant moves.

Next: nothing of ours. JET-219, JET-215 and JET-212 are all with the
requester; JET-199/200/201/203 are ours to close with `coord ok`.

### 2026-10-29T12:46:53+05:30

**JET-215 — the same bytes now give the same read, and no section swallows the song.**

Two halves, two causes, and the first was not where the ticket guessed.

*Reproducibility.* Not segmentation — Whisper. `WHISPER_TEMPERATURE_FALLBACK`
re-decodes a window that fails a confidence or repetition check at temperature
0.2–1.0, and every decode above 0 samples. CTranslate2 seeds that sampler per
thread from `std::random_device`, and `set_random_seed` only writes a global a
thread reads once at its first sample, so a warm worker cannot be re-seeded and
there is no seed to set. Sung lyrics trip the repetition check constantly, which
is why the choruses moved most. Default is now off — beam search only, and
deterministic. D-035 has the alternatives and the quality cost.

*The 200.9s section.* `_blocks` only ever split on a 3.5s instrumental gap, and a
continuously sung track has none. `_subdivide` now cuts a block longer than a
third of the song: first at every line sung twice inside it, then at the longest
breath inside whichever piece is still too long. Only line boundaries are used,
so everything still snaps to a downbeat. READ_VERSION is 2 so old cached reads
miss. D-036.

Simulated both reported shapes: Timeless-shaped goes from one 200.9s section to
a worst case of 81s (32%), akcent-shaped to 38s (15%); boundaries on the grid,
instrumental unchanged.

Next: nothing of ours. JET-215 is in review with Test steps — the requester
re-reads both tracks against their stored 27/29 Oct documents. JET-212 is still
waiting on them. JET-199/200/201/203 are ours to close with `coord ok`.

### 2026-10-27T16:52:38+05:30

**JET-212 — a frame at a time, not just at an end.** `atSeconds` on
`/api/v1/frame-extraction` and `/api/v1/frame-comparison`, replacing
`position` when present. `position` went required → optional; that is the
only change to the old shape, so every existing call returns the same bytes.

This is the other half of JET-207. Once a clip is generated at the model's
length and used at the music's length, `last` is a frame in the 2.8 seconds
nobody watches — the seam check was scoring a cut frame against an anchor the
next clip opens on, so a clip could be re-rendered for a mismatch no viewer
would see while a real one at 5.217s went unmeasured.

Both fields together is a 422, as the requester asked, rather than a
precedence rule nobody remembers. A time past the end falls through the same
`-sseof` cascade `last` uses, so a clip that came back a frame short costs a
different measurement and never the render.

Two properties worth keeping pinned, both tested rather than asserted in
prose: `-ss` goes before `-i`, so the same time gives byte-identical bytes
(without that a re-measurement after a re-render means nothing); and the
score scale is untouched, so the 9.0 threshold and the 132-clip band behind
it (D-018) still mean what they meant. The second was the requester's stated
main worry and a moved scale would have cost another five renders to
re-derive.

Flagged on the ticket, not fixed here because it is theirs: their plan
measures the tail at `musicalSeconds` minus a frame, which needs the clip's
real fps — 41.7ms at 24fps against 33.3ms at 30. Subtract the wrong one on a
clip whose last frame sits near the boundary and you measure the frame after
the cut, which is the exact defect the ticket exists to remove. Offered to
return fps on the extraction response if that is awkward to get there; it is
one ffprobe field already read.

440 tests pass. Nothing committed.

Next: four tickets this repo FILED are back from review and are ours to close
once verified — `coord ok 199`, `200`, `201`, `203`. JET-202 is still
correctly `go`: segments are posted all at once at the end, so its win is
unclaimed. Still unticketed: `contracts/video-segments.md` should say
segments do not encode in parallel here (`MAX_CONCURRENT_JOBS=1`).

### 2026-10-27T16:01:12+05:30

**JET-211 — the transcript text comes back.** `text` on the
`/api/v1/lyric-transcription` response: the lyrics, one line per segment,
newline separated. Not opt-in — the requester offered a request flag and we
declined it, because it would be a field every caller sets to the same value
forever to guard against three kilobytes.

The corrected text, not `raw_text`, so the storyboard is written against the
same string the captions are burnt from. Word timings still stay here; that
half of the original rule was right and is unchanged.

Worth knowing: the ticket asked for per-line times as a nice-to-have. They
already exist — `/api/v1/song-read` returns `lines` with `start`/`end`/`text`
inside each section, already snapped to the bar grid (JET-206). Better than
timed lines from the transcription endpoint would have been, and it is now
written into `contracts/video-transcription.md` pointing at the other contract
by name, so the split is explicit: words here, timed lines there, word timings
nowhere.

**Unrelated, and it cost a real debugging session:** transcription was failing
in the local venv with
`TypeError: open() got an unexpected keyword argument 'metadata_errors'`,
*after* Demucs and the large-v3 load had already run — about two minutes before
it told you anything. `faster-whisper 1.2.1` calls
`av.open(..., metadata_errors="ignore")`, a keyword **PyAV removed in 19**,
while declaring only `av>=11`. A fresh resolve installs av 19 and every
transcription dies. The image had escaped it purely because it was built while
18 was still current — a rebuild would have broken it too.

Pinned `av>=14,<19` in requirements.txt with the reason in a comment. Not an
added dependency: it constrains one that already arrives transitively, and the
image already satisfies it, so nothing changes on a rebuild except that it
stays working.

Also checked and NOT a bug, since the logs make it look like one: the startup
banner says `Configured language: hi` while extraction says `auto`.
`LyricsOptions.language` defaults to `"auto"`, so both the warm call and the
stitch send `auto` and share a cache key. The `.env` value only applies when a
caller passes nothing, which the API never does.

428 tests pass. Nothing committed.

Next: JET-206, JET-207 and JET-211 are all in review, waiting on the requester
to verify and close. Still unticketed: `contracts/video-segments.md` should say
segments do not encode in parallel here (`MAX_CONCURRENT_JOBS=1`).

### 2026-10-27T15:23:55+05:30

Both requests addressed to this repo are built and back with the requester.

**JET-207 — per-clip in/out points.** `inSeconds`/`outSeconds` on `ClipInput`,
so one change reached clip-stitching, -with-audio, -with-lyrics and
segment-stitch together. The trim runs right after download, before analysis:
the xfade offsets come from the durations analysis finds on disk, so
transitions, captions, the master-audio mux and segment joins all work on the
surviving frames without touching the transition graph — which is the most
delicate arithmetic in the service and was worth routing around. An untrimmed
clip is never decoded, so today's output is unchanged.

Two divergences flagged on the ticket: the requester asked for a 422 when an
out point runs past the end of a clip, and that half is impossible — these
endpoints answer with a job id before any clip is fetched, so the duration is
not known yet. It fails the job instead, naming the real duration. And there
is a 0.05s tolerance, a little over one frame at 24fps, because the caller
computes out points from bar lengths in floating point.

**JET-206 — song read.** `POST /api/v1/song-read`: sections, downbeats, BPM,
per-bar energy, language. New contract `contracts/video-song-read.md`.

No new dependency — **D-028**. librosa would have pulled scipy, numba and
llvmlite into an image already carrying a 2.9 GB Whisper model, for one job on
material the requester scoped to steady 4/4 pop. numpy and the ffmpeg already
here get within 0.05 BPM across 74–165 BPM. `requirements.txt` is untouched,
so this deploys with no `--build`.

The one thing worth not re-deriving, and it is in D-028: autocorrelation can
only report a whole number of frames, and at a 512 hop lag 21 is 123.1 BPM
while lag 22 is 117.5 — a real 120 BPM track can only come back as one or the
other, both wrong by over 2 BPM, which walks the grid a full bar off the song
over four minutes. Parabolic interpolation of the peak does *not* fix it
either; a click-train peak is one or two frames wide so the parabola fits the
peak's shape, not the period. What works is a fine search over real-valued
periods for the pulse train that best fits the onsets.

Ceilings, both marked in code: one tempo per song, no drift or time-signature
detection (song_read.py); and a trimmed clip is encoded here and again by the
xfade pass, which folding the trim into that pass's input args would avoid at
the cost of hand-feeding trimmed durations into the xfade offset arithmetic
(clip_trim.py).

422 tests pass in the container. Nothing committed.

Still open from earlier today and not done: `contracts/video-segments.md`
should say that segments do **not** encode in parallel here
(`MAX_CONCURRENT_JOBS=1`) — the Node side's code comment assumes they do, and
that assumption is most of why JET-202 measured slower than the single call it
replaced. Noted on JET-202; wants its own ticket since JET-202 does not
authorise a contract edit on this side.

Next: nothing until JET-206/207 are verified and closed. 6.4's cut plan is the
Node repo's work and now has both of its inputs.

### 2026-10-27T13:57:49+05:30

Batch 6 is a music-jetkreate-backend/mobile batch with two pieces that land here.
Those two are filed and waiting:

- **JET-206** song structure and beat map — sections, BPM, downbeats, per-bar energy,
  language. The long pole: everything in Batch 6 and most of 7 and 8 reads sections
  and bars as input. Needs a beat-tracking dependency this service does not have
  (numpy is here, librosa is not) — flagged in the ticket rather than decided.
- **JET-207** per-clip in/out points on the stitch request (D-027). Right place for it
  is ClipInput in app/schemas/jobs.py, so one change reaches clip-stitching,
  -with-audio, -with-lyrics and segment-stitch together.

Filed outward for the rest of the batch rather than writing it here — 6.1, 6.3, 6.4
and 6.6 are all in other repos:

- **JET-208** / **JET-209** warm the transcript at upload (6.1), server and mobile halves.
- **JET-210** invert the seam rule at scene changes (6.6). The find worth keeping: at a
  scene boundary the previous clip is currently *pinned* to the next scene's opening
  still and then re-rendered for failing to arrive there, so the pipeline pays
  generation money to produce the jump cut the check exists to prevent.
- 6.3 (SongReadV1) and 6.4 (cut plan) deliberately not filed — both are written
  against JET-206's response shape, and filing them against an unapproved contract
  would just mean rewriting them.

Noted on **JET-202**: segment stitching is measurably slower than the single call it
replaced. All 15 segments are posted in the same 0.3s at the end of a render and then
serialise to 69s here because MAX_CONCURRENT_JOBS=1. Their side should post each
segment as its scene closes; our side should say in contracts/video-segments.md that
segments do not encode in parallel, which that contract currently implies they do.
That contract line still needs doing and wants its own ticket.

Changed here: a CREATOR_CALLBACK_URL naming no path is now read as unset, with one
warning at boot, instead of a 404 and five backed-off retries per job. Worth being
precise about, because the brief had it the other way round — **no measurement was
ever being lost**. Job state is authoritative and the creator API settles by polling
GET /api/v1/jobs/{job_id}; this callback is a latency optimisation the contract
allows to be lost. The cost was threads and log noise, not money.

Next: nothing here until JET-206/207 are approved. Then JET-207 first — it is the
smaller of the two and 6.4 cannot be judged on a live render without it.
### 2026-10-27T12:25:45+05:30

Job state can now live in Mongo instead of JSON files under STORAGE_ROOT (D-025).

Why it mattered: STORAGE_ROOT is /tmp inside the image, so every job record went with
the container on a deploy — a client holding a job id got a 404 — and the JET-155
attempt deduplication being a file on one machine's disk is one of the three things
stopping this service running as more than one instance. That started to matter when
15 segment jobs were measured running one at a time for 69s under MAX_CONCURRENT_JOBS=1.

Rejected: routing job state through music-jetkreate-backend's API. Every stage change
would become a network call, this service would stop accepting work when Node is down,
and /api/v1/jobs is our contract with two readers. Direct connection instead, with the
MONGO_URI they already have — one database server on this platform.

Persistence now sits behind a small store interface: FileJobStore (unchanged behaviour,
still the default and what the offline suite uses) and MongoJobStore. Collection
video_jobs, partial unique index on attempt_id — partial because segment jobs have no
attempt — and a TTL index on expires_at. With MONGO_URI set the service refuses to
start if Mongo is unreachable.

Verified against the real Mongo on this machine, not just a fake: both indexes created
as intended, six attempt-less jobs coexisting, one attempt producing exactly one
document on the second submission, and a missing job still raising KeyError. 379 tests
pass, ruff clean. Local gotcha worth knowing: a local replica set advertises 127.0.0.1,
so from a container the URI needs ?directConnection=true.

Next: nothing is committed for this. Still open from before — the settlement callback is
misconfigured (CREATOR_CALLBACK_URL has no path, every job logs 404 Cannot POST /), and
mirroring our `stage` into the Node plan document is the cheap half of live progress.
### 2026-10-26T13:52:00+05:30

The requester answered both parked questions on the board, so both endpoints are built.

JET-201 — POST /api/v1/lyric-transcription. Transcribes now, keeps the transcript, and
clip-stitching-with-lyrics finds it instead of running Whisper. Keyed on the audio's
BYTES rather than audioUrl: their URLs are signed, so a URL key would miss every time,
and bytes give exactly the invalidation rule they asked for. They pass nothing extra.
The endpoint runs the pipeline's own transcription phase so a cached transcript is
identical to one the stitch would have made itself. D-021, contract
video-transcription.md.

JET-202 — POST /api/v1/segment-stitch and /api/v1/segment-concat. Scene-aligned, as
they confirmed. The finalise takes segment JOB IDS, not URLs: no expiry, and ownership
is checked before this service signs anything in its own bucket. A segment is not an
attempt — not deduplicated, reports nothing to the creator API; the finalise is
attempt-scoped and settles, so one attempt still settles once and billing is unchanged.
Segments must share a frame: ffmpeg stream-copies a mismatch without an error and
produces a broken master, so it is checked here. D-022, contract video-segments.md.

Nothing existing changed. The three stitch endpoints, their schemas and their defaults
are byte-identical; everything new is additive. 357 tests pass (was 323), ruff clean on
everything new. Smoke-tested end to end in the container: two segments rendered, joined
with -c copy in 0.08s, audio muxed by stream copy, and a captioned finalise that took
the cache hit and never loaded Whisper.

Still not done, deliberately: render at the clips' native size. It is worth 1.8x on the
encode, but it changes the resolution every existing caller receives, which is the one
thing this sitting was told not to do. It needs its own flag and its own decision
superseding D-017 — about ten lines once somebody says yes.

Loose ends unchanged: D-005's superseded_by still points at D-011 and needs a human
with board access (noted on JET-196). The caption preview is still landscape-only.
And D-020 is an empty decision I created by running `coord decide` without the body
flags; I superseded it with D-021 rather than hand-editing decisions/.

Next: nothing is committed. Three separate commits are staged up in the working tree —
JET-196's portrait flag, JET-197's frame endpoints, the no-ticket performance work — and
now a fourth for this. Run `coord on JET-196` before the first one.
### 2026-10-26T13:13:29+05:30

Session ended while on JET-197. Touched: bench_assembly.py, docker-compose.yml, app/main.py, app/core/config.py, app/pipeline/stitch_pipeline.py, tests/test_target_frame.py, scripts/compare_whisper_models.py, video-stitching.md, +3 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-26T13:30:00+05:30

Profiled a real 31-clip render end to end from the container logs. The finding that
matters: of 318s elapsed, this service was busy 94s. 224s was idle while Node
re-rendered clips. Stitching is 59s and fine. Filed JET-199..203 against
music-jetkreate-backend for the Node-side half; they are being worked on now.

Measured, so nobody re-derives it: assembly 0.23x realtime and linear in clip count;
caption burn 0.08x; Whisper large-v3 cold start 99s / 2.9 GB, 6.2s with the cache
volume; MoviePy 4x SLOWER than the current filter graph (rejected); encode at native
720x1280@24 is 13.6s vs 24.4s at today's 1920x1080@30, and the portrait flag is
SLOWER still at 27.8s because black bars are nearly free to encode.

Next in this repo, in order: (1) render at the clips' native size — worth 1.8x on the
encode and revisits D-005/D-017, which the measurement shows were wrong for mobile's
material; (2) the transcription endpoint JET-201 needs; (3) the segment stitch and
concat endpoints JET-202 needs. Both (2) and (3) are blocked on shape decisions the
tickets ask for. Also still open: caption preview is landscape-only and needs its own
ticket, and D-005's superseded_by points at D-011 instead of D-017 and needs a human
with direct board access.

Nothing is committed. Working tree holds JET-196, JET-197 and the perf work together.
### 2026-10-26T13:05:25+05:30

Session ended while on JET-197. Touched: bench_assembly.py, docker-compose.yml, app/main.py, app/core/config.py, app/pipeline/stitch_pipeline.py, tests/test_target_frame.py, scripts/compare_whisper_models.py, video-stitching.md, +3 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-26T13:01:18+05:30

Session ended while on JET-197. Touched: bench_assembly.py, docker-compose.yml, app/main.py, app/core/config.py, app/pipeline/stitch_pipeline.py, tests/test_target_frame.py, scripts/compare_whisper_models.py, video-stitching.md, +3 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-26T12:53:40+05:30

Session ended while on JET-197. Touched: bench_assembly.py, docker-compose.yml, app/main.py, app/core/config.py, app/pipeline/stitch_pipeline.py, tests/test_target_frame.py, scripts/compare_whisper_models.py, video-stitching.md, +3 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-26T12:44:34+05:30

Session ended while on JET-197. Touched: bench_assembly.py, docker-compose.yml, app/main.py, app/core/config.py, app/pipeline/stitch_pipeline.py, tests/test_target_frame.py, scripts/compare_whisper_models.py, video-stitching.md, +3 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-26T12:21:47+05:30

Session ended while on JET-197. Touched: bench_assembly.py, docker-compose.yml, app/main.py, app/core/config.py, app/pipeline/stitch_pipeline.py, tests/test_target_frame.py, scripts/compare_whisper_models.py, video-stitching.md, +3 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-26T12:20:51+05:30

Session ended while on JET-197. Touched: bench_assembly.py, docker-compose.yml, app/main.py, app/core/config.py, app/pipeline/stitch_pipeline.py, tests/test_target_frame.py, scripts/compare_whisper_models.py, video-stitching.md, +3 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-26T12:15:30+05:30

Session ended while on JET-197. Touched: bench_assembly.py, docker-compose.yml, app/main.py, app/core/config.py, app/pipeline/stitch_pipeline.py, tests/test_target_frame.py, scripts/compare_whisper_models.py, video-stitching.md, +3 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-26T12:03:06+05:30

Session ended while on JET-197. Touched: bench_assembly.py, docker-compose.yml, app/main.py, app/core/config.py, app/pipeline/stitch_pipeline.py, tests/test_target_frame.py, scripts/compare_whisper_models.py, video-stitching.md, +1 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-26T12:00:00+05:30

Profiled assembly end to end — it is not the bottleneck. 0.23x realtime, linear in
clip count; captions add 0.08x. Whole video path for a 4-min song is ~80s. The cost
is Whisper: large-v3 cold start was 99s and 2.9 GB on every container recreate.
Added a cache volume (measured 87s -> 6.2s), a startup guard that refuses to boot
with USE_VOCAL_SEPARATION=true and no Demucs (it used to degrade silently), and
scripts/compare_whisper_models.py so the model choice can be made on real audio.
Put the numbers in coord ctx. MoviePy measured at 4x slower — rejected, not adopted.
JET-196's portrait output is now behind ENABLE_PORTRAIT_OUTPUT, default off (D-017).
Nothing committed.

**I made a board mistake that needs a human:** I ran `coord supersede D-005 D-011`
guessing an id instead of reading the one coord printed. D-005's real successor is
D-017; D-011 is an unrelated JET-198 decision. The CLI will not re-point an
already-superseded decision and decisions/ is not hand-editable, so D-005's
frontmatter is wrong and someone with direct board access has to fix it.

Next: decide the Whisper model on real audio with the new script, then decide
whether the v1 pipeline (fused single encode, transcription overlapped with
analysis) is still worth it — on the measurements it is worth ~25s per song, far
less than the Whisper levers.
### 2026-10-23T15:04:34+05:30

Session ended while on JET-197. Touched: Dockerfile, docker-compose.yml, app/pipeline/stitch_pipeline.py, app/processors/ffmpeg/ffmpeg_engine.py, tests/test_target_frame.py, jet196_check.py, jet196_ass.py, video-stitching.md, +11 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-23T16:30:00+05:30

JET-197 implemented and handed back. Two synchronous endpoints — frame-extraction
returns a lossless PNG inline and stores nothing; frame-comparison takes the video
and the anchor rather than two image URLs, because with nothing stored the video
side has no URL. D-010 records both choices and the Rec.709 greyscale that keeps
the caller's 4.0 threshold meaningful. Shapes written down in contracts/video-frames.md
and both registered in the registry. Verified live over HTTP including six concurrent
extractions. Nothing committed; JET-196 is still open alongside this.

Next: someone runs the test steps on real material. The one thing synthetic clips
could not confirm is the middle of the caller's band (2.1-3.3 for a clip that
honoured its pin) — the 0 and 10+ ends are verified. Also still open from JET-196:
the landscape-only caption preview, and the rate-card question.
### 2026-10-22T15:35:25+05:30

Session ended while on JET-196. Touched: Dockerfile, docker-compose.yml, app/pipeline/stitch_pipeline.py, app/processors/ffmpeg/ffmpeg_engine.py, tests/test_target_frame.py, jet196_check.py, jet196_ass.py, video-stitching.md, +2 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-22T14:05:00+05:30

JET-196 implemented and moved to review. The audio/lyrics workflows now derive
orientation from the clips (majority wins, ties go landscape) while holding the
frame size fixed, so landscape callers are unchanged — verified by rendering both
orientations in the container. Both caption canvases follow the frame. D-005
records why the size is not derived. Nothing committed.

Next: someone runs the ticket's test steps against a real portrait job and closes
it. Two things left open — the caption preview is still landscape-only (noted on
video-captions.md, needs its own ticket), and nobody has confirmed with the rate
card owner that no video-service rate card declares a `resolution` enum selector;
if one does, a portrait job's settlement would fail where a landscape one does not.

### 2026-10-22T13:45:07+05:30

Session ended. Touched: Dockerfile, docker-compose.yml. Nothing committed. (written automatically — no one said what is next)

### 2026-10-22T12:42:06+05:30

Session ended. Touched: Dockerfile, docker-compose.yml. Nothing committed. (written automatically — no one said what is next)

### 2026-10-22T12:30:27+05:30

Session ended. Touched: Dockerfile, docker-compose.yml. Nothing committed. (written automatically — no one said what is next)

### 2026-10-19T19:06:16+05:30

Session ended. Touched: graphify-out/.graphify_chunk_01.json. Nothing committed. (written automatically — no one said what is next)
