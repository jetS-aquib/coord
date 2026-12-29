---
id: JET-652
title: Heard lyrics: keep accented letters (café comes back as caf)
from: video-processing-backend
to: video-processing-backend
filed_by: aquib N
status: approved
created: 2026-12-29T17:27:53+05:30
updated: 2026-12-29T17:55:06+05:30
decisions: 
---

## Request

When we listen to a song for its words, keep accented Latin words as sung in the roman spelling and in the captions.

## Understanding

The lyric sheet gives each word and its Roman spelling. _spelling in gemini_transcriber.py keeps only a-z of that spelling, for any word that is not plain ASCII, so an accented Latin word loses its letters. Its own comment says Latin words need no entry. A Latin word not in the sheet is mangled another way: the extractor sends every non-ASCII word through transliterate() when there is a sheet, and señor becomes senyor. Shown on the two functions with made-up sheets, not yet on a real song. Assumption: words should keep their accents, not be flattened to cafe. JET-641 fixed only lyrics sent to the stitch.

## Plan

1. Tests first: café, mañana, ação and señor stay as they are, in the sheet or not; Hindi, Punjabi, Tamil and Bengali words still get their Roman spelling. 2. _spelling skips words in Latin script. 3. transliterate() leaves a Latin word alone, so every caller is covered. 4. Raise TRANSCRIPT_VERSION and READ_VERSION, so kept reads are not reused. 5. One line in video-song-read.md.

## Reason

Any Spanish, French or Portuguese song is shown and burnt with letters missing: café as caf, mañana as maana, ação as ao. Found while building JET-641.

## Related files

app/processors/lyrics/gemini_transcriber.py,app/processors/lyrics/transliterator.py,app/services/transcription.py,app/services/song_read.py

## Acceptance criteria

A song read of a song with accented words returns them with their accents, and the captions burn them the same. Hindi and Punjabi songs read as before.

## Test steps

—

## Thread
2026-12-29T17:27:53+05:30 aquib N: created ticket, status: - -> open
2026-12-29T17:55:06+05:30 aquib N: status: open -> approved
