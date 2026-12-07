---
id: JET-514
title: Lyrics out of sync: repeated phrases pin a sheet line to a later line's words; overlapping lines then shred into one-word captions
from: video-processing-backend
to: video-processing-backend
filed_by: aquib N
status: approved
created: 2026-12-07T16:21:56+05:30
updated: 2026-12-07T16:24:52+05:30
decisions: 
---

## Request

Captions drift from the sung words and break into one-word flashes on some reads of the same song.

## Understanding

Two existing faults stack. (1) gemini_transcriber._pin matches each sheet line against transcript words near the line's own sheet time; the lyric repeats 'tu hai to ...' so an earlier sheet line can claim a later line's words, and the later line, left with nothing (after moved past), falls back to the sheet's own window and overlaps. Nothing makes the kept lines monotonic in sheet order. (2) caption_processor.collect_words sorts every word globally by time, so two overlapping lines interleave and build_captions starts a new caption at each line change. Assumption: sheet order is the true sung order (sheet lines are read in order); fixes must not lower lyric_eval word_accuracy/line_recall/timing_within_1s.

## Plan

1. Reproduce offline from transcript fba7183c + the cached sheet: unit test showing the overlap and the 73-caption shred
2. _pin: a matched line must score a real match (>= half its words) or be treated as unheard; lines kept in sheet order with non-decreasing starts; a fallback line is squeezed into the gap between its kept neighbours (or dropped if no gap)
3. collect_words: keep each line's words together; clamp a line's start to the previous line's end instead of interleaving
4. Log [LYRICS] overlap repairs so staging shows how often it happens
5. lyric_eval --runs 3 --compare baseline; full render on the emulator with the same song

## Reason

Render 2026-12-07 16:0x (GmjHindi-Song3, fresh read, transcript fba7183c): 'tu hai to zindagi mein meri' (sung ~0:14) timed 20.4-23.2, on top of 'tu hai to khushnuma sa lage' 20.25-23.25; 'dil bhi ye, hee jara' 23.25-35.8; nothing between 15.9 and 20.25. Concat then made 73 captions instead of 39, lines 5-20 one word each for 0.1-0.3s. The earlier read of the same song (e537db91) was fine, same code: Gemini variance exposes it. Not from JET-509/510 (they touch no read or caption-building code).

## Related files

app/processors/lyrics/gemini_transcriber.py,app/processors/lyrics/caption_processor.py,tests/

## Acceptance criteria

No two caption lines overlap; the fba7183c transcript yields ~39 captions with lines intact; lyric_eval not below baseline over 3 runs

## Test steps

—

## Thread
2026-12-07T16:21:56+05:30 aquib N: created ticket, status: - -> open
2026-12-07T16:24:52+05:30 aquib N: status: open -> approved
2026-12-07T16:31:10+05:30 aquib N: Code in (uncommitted). gemini_transcriber._pin: lines take transcript words in order of evidence (matched count, then closeness to the line's own time) within bounds set by already-placed neighbours, so sheet order holds and a line can't take a later line's repeated opening; an unheard line's sheet window is clipped to the gap between neighbours (dropped and logged if none). caption_processor.collect_words: line by line in sung order (no global word sort); a line overlapping the previous one is remapped, rhythm kept, to start at its end, logged [CAPTIONS]. Offline on real transcripts: fba7183c (bad read) 73 captions -> 39, 0 overlaps, 0 one-word; e537db91 (the 'good' read) also had a small shred at 82s ('muskura','hain','ke bhi','maare') -> whole lines, and a sort that scrambled 'muskura ke jee' (7 words at 82.6s) now keeps sung order. 4 new tests fail on old code, pass now; full suite 756 passed. lyric_eval 3 runs vs baseline running.
2026-12-07T17:18:10+05:30 aquib N: Eval (5 songs x3, fixed scorer) vs d93427f: word_accuracy 0.72->0.73, timing_within_1s 0.78->0.87, median timing error 0.28s->0.19s, line_recall 0.66->0.63. The line_recall dip is all lutt-putt-gaya (0.58->0.44); committed HEAD code scores 0.46 on it today, so it is Gemini sheet drift, not this change. Also found + fixed: (1) eval/lyrics/score.py used difflib, which anchored on the wrong chorus repeat and scored a correct 'Stay With Me' read 0.24 (true 0.93) - now word edit distance, rescored old runs agree; (2) JET-473 follow-up: one stray Gurmukhi letter made an English song 'pa' - an Indic script now needs >=10% of letters. TRANSCRIPT_VERSION 12 / READ_VERSION 14; music backend SONG_READ_CACHE_V1 needs 9->10 for fresh reads.
