---
id: JET-641
title: Timed lyrics: keep accented Latin words as written (café is burnt as chafé)
from: music-jetkreate-backend
to: video-processing-backend
filed_by: aquib N
status: in_progress
created: 2026-12-29T02:15:12+05:30
updated: 2026-12-29T17:23:00+05:30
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

—

## Thread
2026-12-29T02:15:12+05:30 aquib N: created ticket, status: - -> open
2026-12-29T17:21:06+05:30 aquib N: status: open -> approved
2026-12-29T17:23:00+05:30 aquib N: status: approved -> in_progress
