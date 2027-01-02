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

