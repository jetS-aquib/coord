# video-processing-backend — aquib N

- **Current task:** JET-678 (up/down slides and wipes accepted by the stitch) committed e4080e1 on feat/batch-6-lyrics, not pushed; 940 tests pass. JET-670 (trimmed clips are exact 30 fps frames) committed c78af60 on feat/batch-6-lyrics, not pushed; 928 tests pass. JET-641 fc2bc0b (accented words in captions) and JET-651 1deddf9 (usage on lyric-alignment) committed on feat/batch-6-lyrics, not pushed, handed back; 915 tests pass. JET-652 (heard lyrics keep accented letters) committed a751185, not pushed, handed back; 917 tests pass. JET-639 committed 8640f29, not pushed, handed back; its new baselines are committed as f9d667b. JET-638 waiting for the dev. Before that: Batch 6 on feat/batch-6-lyrics (stacked on feat/jet-604-media-tools), committed, not pushed: JET-511 follow-up ef874fd, JET-628 f2632b6 and 0416d9d (handed back), JET-270 3cfb6a8 and 86ee3a4 (20 songs reviewed, baselines saved). JET-630 parked by the dev (D-161). 887 tests pass. JET-604 built on feat/jet-604-media-tools (stacked on feat/jet-617-gemini-usage), committed a16476b, not pushed, handed back: audio-slice, media-measure, panel-crop, sound-over-clip; 843 tests pass. JET-617 committed baa45b8 on feat/jet-617-gemini-usage, not pushed, handed back (lyric reads report Gemini tokens per model as optional `usage`; 816 tests pass). JET-588 ad7910e, JET-579 d367cc2, JET-577 808ec52, JET-561 21cc5d2 committed, waiting on staging checks.
- **Status:** waiting on human
- **Blockers:** none for batch 6. JET-232, JET-233, JET-222, JET-219, JET-215 and JET-212 are with the requester; JET-199/200/201/203 are ours to close with `coord ok`
- **Last updated:** 2026-12-31T13:56:50+05:30

## Handoff notes

<!-- newest first: add a new "### <timestamp>" block on top; what was done, what's next -->
### 2026-12-31T13:56:50+05:30
JET-678 committed as e4080e1, not pushed: the filter builder reads its allowed transitions from the selector's list (`TRANSITIONS`), so slide/wipe up/down render instead of failing the final cut. Next: dev presses 'Try the cut again' on mvr_1798703787191_f876b4bf in Iris.

### 2026-12-31T00:11:50+05:30
JET-670 video service part committed as c78af60, not pushed. Next: the music backend places cuts on 1/30 s of the whole film and builds new segments, then the Hindi film is stitched again and measured.

### 2026-12-30T19:40:48+05:30
JET-670 built, not committed: `trim_clip` resamples to 30 fps and returns exactly round(length x 30) frames. Ten clips joined were 8 frames long before, 0 now. Next: dev says commit; the music backend does its own part (cuts on 1/30 s of the whole film) and must not reuse kept segments when the film is stitched again.

### 2026-12-29T18:00:25+05:30
JET-652 committed as a751185, not pushed. Next: dev decides on JET-638 and closes 639, 641, 651, 652, 270, 628 at the final check. At release: video service first, then raise SONG_READ_CACHE_V1 in the music backend so stored songs are read again.

### 2026-12-29T17:57:20+05:30
JET-652 built, not committed: `is_latin` in transliterator.py keeps Latin words out of the lyric sheet spelling and the Hindi rules. TRANSCRIPT_VERSION 16, READ_VERSION 18. La Bamba read for real: "seré" and "mí" kept. Next: dev says commit.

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

