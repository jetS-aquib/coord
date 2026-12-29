---
id: JET-641
title: Timed lyrics: keep accented Latin words as written (café is burnt as chafé)
from: music-jetkreate-backend
to: video-processing-backend
filed_by: aquib N
status: review
created: 2026-12-29T02:15:12+05:30
updated: 2026-12-29T17:25:06+05:30
decisions: 
---

## Request

On the timedLyrics path, burn a Latin-script word as it was sent. Only words in an Indic script should get a Roman spelling.

## Understanding

as_lyrics in creator_lines.py calls transliterate() on any word that is not plain ASCII. transliterate('café','hi') gives 'chafé' and transliterate('mañana','hi') gives 'manyana' (both run on 2026-12-29). lyric_extractor.py avoids this by checking _ROMANIZABLE first. Assumption: as_lyrics should use the same check.

## Plan

1. Test first: café, mañana and naïve come out unchanged; a Devanagari and a Gurmukhi word still get a Roman spelling.
2. In as_lyrics, transliterate only when _ROMANIZABLE matches the word.
3. One line in video-stitching.md.

## Reason

JET-640 sends timedLyrics on every captioned stitch, so this now reaches every Spanish, French or Portuguese song. The transcript path does not have the problem.

## Related files

app/processors/lyrics/creator_lines.py,app/processors/lyrics/lyric_extractor.py

## Acceptance criteria

A stitch sent timedLyrics with café and mañana burns those exact words. Hindi words are still burnt in Roman letters.

## Test steps

1. Restart the video service locally from feat/batch-6-lyrics.
2. In the app, use a song whose stored lyrics include "café" and "mañana" (or give those words as its lyrics), and make a film with captions in Roman letters.
3. The captions should read "café" and "mañana", not "chafé" and "manyana".
4. Do the same with a line in Hindi script: it should still be burnt in Roman letters ("नमस्ते" as "namaste").

## Thread
2026-12-29T02:15:12+05:30 aquib N: created ticket, status: - -> open
2026-12-29T17:21:06+05:30 aquib N: status: open -> approved
2026-12-29T17:23:00+05:30 aquib N: status: approved -> in_progress
2026-12-29T17:25:05+05:30 aquib N: Built, not committed. Hindi and Punjabi words still get their Roman spelling; every other word is burnt as sent. 915 tests pass. The assumption that the transcript path is fine is wrong: when the lyric sheet has an accented word, _spelling in gemini_transcriber.py strips the accented letter, so café becomes caf and mañana becomes maana in what we heard ourselves. Not fixed here: it changes what song reads answer, so it needs its own yes.
2026-12-29T17:25:06+05:30 aquib N: status: in_progress -> review
2026-12-29T17:28:24+05:30 aquib N: Committed as fc2bc0b, not pushed. The transcript-path fault is filed as JET-652.
