---
id: JET-651
title: Report the tokens a lyric timing used
from: music-jetkreate-backend
to: video-processing-backend
filed_by: aquib N
status: review
created: 2026-12-29T17:08:02+05:30
updated: 2026-12-29T17:25:06+05:30
decisions: 
---

## Request

Return usage on POST /api/v1/lyric-alignment, in the same shape as song-read.

## Understanding

Timing given lyrics makes one short Gemini call that writes Roman words in their own script. The answer does not say what it used, so its cost is missing from our logs. Assumption: the usage counter from JET-617 can be reused. The music backend already logs usage when it is there.

## Plan

1. Test: usage is in the answer, the same id on a cached answer, absent when no call was made. 2. Add the optional usage field. 3. Update video-lyric-alignment.md.

## Reason

Every AI call must be logged with its cost.

## Related files

app/services/lyric_alignment.py,app/api/v1/routes/lyric_alignment.py,app/schemas/lyric_alignment.py

## Acceptance criteria

A first timing logs one row in the music backend; asking again adds none.

## Test steps

1. Restart the video service and the music backend locally.
2. Give lyrics typed in Roman letters on a song that has not been timed today, and wait for the word times.
3. The music backend's AI call log should have one new row for gemini-3.6-flash, with tokens.
4. Send the same lyrics for the same song again: no new row.

## Thread
2026-12-29T17:08:02+05:30 aquib N: created ticket, status: - -> open
2026-12-29T17:21:10+05:30 aquib N: status: open -> approved
2026-12-29T17:23:00+05:30 aquib N: status: approved -> in_progress
2026-12-29T17:25:05+05:30 aquib N: Built, not committed. usage has song-read's shape, is kept with the cached answer under the same id, is absent when no call was made, and is on the callback of a timing that fails after the call. 915 tests pass, and one real call reported 136 tokens in, 117 out. Answers cached before this have no usage until they expire (a day).
2026-12-29T17:25:06+05:30 aquib N: status: in_progress -> review
2026-12-29T17:28:24+05:30 aquib N: Committed as 1deddf9, not pushed.
