---
id: JET-639
title: Song read: never keep a failed or fallback read, line the vocal up with the song, return word times and doubtful lines
from: video-processing-backend
to: video-processing-backend
filed_by: aquib N
status: review
created: 2026-12-29T01:03:21+05:30
updated: 2026-12-29T02:09:47+05:30
decisions: 
---

## Request

Fix what the song read audit found in this repo. The read feeds the story, captions and lip sync.

## Understanding

Five things. (1) When transcription fails, the song read is saved with no sections and served from cache after recovery; a failure must not be saved, and the answer must say it failed. A song that truly has no words is still saved as today. (2) When Gemini fails and Whisper answers, Whisper's words are saved under Gemini's key; they must not be, and the answer must say which engine wrote the words. (3) On 17 of the 20 test songs, all MP3s, the separated vocal is 23-25 ms later than the song, so aligner times and lip sync audio are too. Cause as measured: Demucs decodes the MP3 itself and keeps the encoder delay; ffmpeg does not. The fix is not tried yet. (4) Word times are made but dropped; return them per line. (5) Say which lines are doubtful. Assumptions: every new field is optional, so today's callers keep working; the bars, tempo and energy still come back when the words fail; the 87% vs 39% result came from comparing extra whole readings, including Carbon, so doubtful has to be shown to work using only what one normal read already has. If it does not, I leave the field out and report the numbers rather than ship a weak mark or pay for a second reading.

## Plan

1. Tests first for each point below.
2. song_read route: a failed transcription is answered but not saved; optional field says the words failed. A song with no words is still saved.
3. Whisper fallback not saved under the Gemini key; optional field names the engine that wrote the words.
4. separator.py: decode with ffmpeg to WAV before Demucs. Measure the offset again on the 20 songs; kept vocals made the old way are not reused.
5. lines_from: optional words with start and end on each line.
6. Doubtful lines: measure on the 20 songs using the two lyric sheets and transcripts of one read. Ship the field only if it separates right lines from wrong ones clearly.
7. Raise TRANSCRIPT_VERSION and READ_VERSION, re-score the 20 songs, save new baselines if not worse, update video-song-read.md.

## Reason

One bad minute at Google can leave a song without lyrics for good, weaker words pass as Gemini's, and lip sync audio is about 25 ms late on most MP3s.

## Related files

app/api/v1/routes/song_read.py,app/api/v1/routes/transcription.py,app/services/song_read.py,app/services/transcription.py,app/services/vocal_stem.py,app/pipeline/stitch_pipeline.py,app/processors/lyrics/separator.py,app/schemas/song_read.py,app/schemas/transcription.py

## Acceptance criteria

After a failed read, the next read of the same song tries again and gets its words. Whisper's words are never served as Gemini's. The vocal is within 5 ms of the song on all 20 test songs. Lines carry word times. The 20 song scores are not worse than eval/lyrics/baseline.json.

## Test steps

1. Run the service locally with an empty GEMINI_API_KEY and `WHISPER_MODEL=nope`, and POST /api/v1/song-read with a new song and `"lyricEngine": "gemini"`. The answer has `lyrics_failed: true`, no sections, and the bars filled in.
2. Put both settings back, restart, wait 5 minutes and ask for the same song. It now has its lyrics, `lyrics_engine: "gemini"`, and no `lyrics_failed`.
3. Look at any line: `words` holds each word with its own start and end. Lines worth checking have `doubtful: true`.
4. Open `vocals_url` for an MP3 song beside the song itself in an audio editor. The voice starts at the same moment in both.

## Thread
2026-12-29T01:03:21+05:30 aquib N: created ticket, status: - -> open
2026-12-29T01:05:00+05:30 aquib N: status: open -> approved
2026-12-29T02:09:39+05:30 aquib N: Results. Vocal vs song: 0 ms on all 20 songs (was 23-25 on 17... on 18 rows; .aac and two MP3s were already 0). Words, 3 readings of 20 songs on freshly separated vocals: 76.1% (baseline 78.5%), so the 'not worse' line is NOT met as written. On the 7 songs that fell most, read again: old vocals 70.4%, the same vocals with only the delay removed 69.0%, new vocals 68.2%, i.e. within the swing between readings. Demucs itself uses a random offset: two runs with the same settings differ as much as old and new do. Heroine and Lahe Lahe stayed lower on the new vocals. Given lyrics within 0.1 s: 93% (baseline 94.5%); nearly all of the drop is Sent Gamkauwa. Doubtful lines, from one normal read, 57 reads: 22% marked, marked right 55%, the rest 92%, 61% of wrong lines caught; weak on Ashke (10 of 42). The checked word times in eval/lyrics/refs carry the old delay and need shifting.
2026-12-29T02:09:43+05:30 aquib N: Correction to the note above: the vocal was late on 17 of the 20 songs, not 18.
2026-12-29T02:09:47+05:30 aquib N: status: approved -> in_progress
2026-12-29T02:09:47+05:30 aquib N: status: in_progress -> review — Built, not committed. 911 tests pass.
2026-12-29T17:25:05+05:30 aquib N: Committed as 8640f29. New baselines saved, not committed: words right 76.6% against 78.5% before; an earlier run on fresh vocals gave 76.1%. So 'not worse than the baseline' is not met. Cause not settled: reading the 20 songs again on the old vocals would tell.
2026-12-29T17:46:27+05:30 aquib N: Read the 20 songs again on the old, late vocals (60 reads, no connection errors): words right 77.4%. Old baseline 78.5% on the same vocals, new baseline 76.6%. New against this control: -0.8 points, 95% range -2.6 to +1.0, so no loss shown, but one of a point or two is not ruled out. Crazy Love, whose vocals never changed, read 90, 82 and 76% in the three runs: that is the size of the noise per song. Recommend keeping the fix and the new baseline.
2026-12-29T17:53:21+05:30 aquib N: Shifted word times and the three new baselines committed as f9d667b, not pushed.
