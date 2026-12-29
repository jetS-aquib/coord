---
id: JET-638
title: Read a song again with a stronger model, when a person asks
from: video-processing-backend
to: video-processing-backend
filed_by: aquib N
status: open
created: 2026-12-29T00:58:18+05:30
updated: 2026-12-29T00:58:18+05:30
decisions: 
---

## Request

Let a person ask for a second reading of a song whose lyrics look wrong, with gemini-4-carbon writing the lyric sheet.

## Understanding

Only on a person's tap, never automatic: no signal we tried picks the songs it helps (JET-270 thread). Carbon took Timeless from about 67% to 83% of words right in 4 of 4 readings, gave Sent Gamkauwa nothing, and was worse on Do This Everyday and Sajan Sajan. So the new reading must be shown beside the old one for the person to choose, not replace it. Assumptions: normal reads stay exactly as they are; about 0.40 USD of lyric sheet calls each time; the music backend and the apps need their own requests for the button, the choice and any charge, filed once this one is approved.

## Plan

1. Tests first: absent field = today's read and cache key; the stronger read has its own key; usage reports the Carbon model.
2. Optional field on song-read (and lyric-transcription and the stitch, so all three find the same transcript).
3. SHEET_MODEL chosen per request instead of a constant.
4. Score it on the 20 songs through the new field.
5. Contract video-song-read.md updated.

## Reason

Some songs stay badly read by the normal model, and the lyrics feed the story, captions and lip sync.

## Related files

app/schemas/song_read.py,app/schemas/transcription.py,app/api/v1/routes/song_read.py,app/services/song_read.py,app/services/transcription.py,app/processors/lyrics/gemini_transcriber.py

## Acceptance criteria

Without the field nothing changes. With it, Timeless scores about 0.83 words right, and the first reading is still there to go back to.

## Test steps

—

## Thread
2026-12-29T00:58:18+05:30 aquib N: created ticket, status: - -> open
2026-12-29T17:13:49+05:30 aquib N: Checked 2026-12-29. Less useful now: people can give the right lyrics (JET-629), which beats a second guess, and the stronger model helped clearly on one song of 20. Suggest dropping it, or coming back after release if people ask.
