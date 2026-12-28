---
id: JET-639
title: Song read: never keep a failed or fallback read, line the vocal up with the song, return word times and doubtful lines
from: video-processing-backend
to: video-processing-backend
filed_by: aquib N
status: approved
created: 2026-12-29T01:03:21+05:30
updated: 2026-12-29T01:05:00+05:30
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

—

## Thread
2026-12-29T01:03:21+05:30 aquib N: created ticket, status: - -> open
2026-12-29T01:05:00+05:30 aquib N: status: open -> approved
