---
id: JET-628
title: Time given lyrics to the song: every word's start and end, and burn those words
from: music-jetkreate-backend
to: video-processing-backend
filed_by: aquib N
status: review
created: 2026-12-28T00:47:19+05:30
updated: 2026-12-28T14:58:26+05:30
decisions: D-160, D-162
---

## Request

When a person gives us the right lyrics, say when each word is sung, and use those words and times in the captions.

## Understanding

The forced aligner (JET-323, aligner.py) already times words on the vocal stem, but it is off by default and only runs inside the Gemini read. It was paused because Gemini's text was wrong, not the timing; lyrics from a person remove that problem. New endpoint only: audio + lines (optional rough line or word times) in, words with start, end and a sureness out. Existing reads, stitches and defaults do not change. The stitch today can only replace the text of lines it heard, so given lyrics also need an optional way to replace the transcript completely, with their word times. Assumptions: Indic text is romanized for the aligner only and comes back as typed; the aligner may miss 0.1 s on rap, chants or Bhojpuri (4 of 51 lines were sure on Sent Gamkauwa with Gemini's text), and the test in JET-270 decides that. Its 1.2 GB model must be on the server before release.

## Plan

1. Tests first: words in = words out, order kept, unsure words marked, repeated lines, a line that is never sung.
2. POST /api/v1/lyric-alignment (audioUrl, lines), using vocal_stem and aligner.align; long songs answer 202 and call back, as song-read does.
3. Rough times from .lrc/.srt are hints for where to look, never trusted as exact.
4. Stitch: optional lyric words with times that replace the transcript; absent = today.
5. Put the aligner model in the image or its cache volume, and report memory and seconds per song.
6. Measure on the JET-270 songs; tune only if the score goes up on all of them.
7. Contract: video-lyric-alignment.md, and the stitch field.

## Reason

Batch 6 goal: with lyrics given, 95% of words within 0.1 s. Typed lyrics are spread evenly today (D-097), so they are not in time.

## Related files

app/processors/lyrics/aligner.py,app/processors/lyrics/creator_lines.py,app/services/lyric_alignment.py,app/api/v1/routes/,app/schemas/

## Acceptance criteria

On the JET-270 songs with checked lyrics, 95% of words start within 0.1 s, or the songs that miss it are named with the reason. Reads and stitches without the new fields are unchanged.

## Test steps

1. In video-processing-backend, on `feat/batch-6-lyrics`, run `.venv/bin/python -m pytest tests/test_lyric_alignment.py tests/test_aligner.py -q`. Expect all to pass.
2. Run `.venv/bin/python scripts/lyric_eval.py --given aligner`. Expect about 95% on "CHECKED SONGS" (18 songs on 2026-12-28), with the songs that miss named under it. It takes about 5 minutes.
3. After a deploy, call `POST /api/v1/lyric-alignment` through the music backend's signed client with a song's `audioUrl` and its `lines`. Expect every word back as typed, in order, with `start`, `end` and `sure`. The same call again answers at once with `"cached": true`.
4. Make a lyrics stitch with those lines as `timedLyrics`: the captions show exactly those words as they are sung. The same stitch without the field looks as it did before.

## Thread
2026-12-28T00:47:19+05:30 aquib N: created ticket, status: - -> open
2026-12-28T00:51:38+05:30 aquib N: status: open -> approved
2026-12-28T01:21:04+05:30 aquib N: linked decision D-160 (Given lyrics are timed by their own endpoint and burnt through timedLyrics, not by changing song-read)
2026-12-28T01:21:32+05:30 aquib N: Built, not committed: POST /api/v1/lyric-alignment, timedLyrics on the lyrics stitches and segment-concat (v1, v2), contracts video-lyric-alignment.md, video-stitching.md, video-segments.md, D-160. Mac timing: 20-44 s a song after separation, about 3.4 GB peak, on a loaded machine; not measured on the server. The model downloads once into the torch-cache volume. BLOCKER for release: MMS_FA weights are CC-BY-NC 4.0 (non-commercial). The 95% target is unproven until JET-270 has checked songs.
2026-12-28T01:45:57+05:30 aquib N: Replacement for MMS_FA found, not wired in yet: omniASR CTC 300M v2 by Meta. Weights and code are Apache-2.0 (github.com/facebookresearch/omnilingual-asr); Hindi, Punjabi and Bhojpuri are in its language list. It loads in torchaudio's wav2vec2 model with no new package; 1.3 GB.
Tried on 5 songs against unchecked line times. Lines within 0.3 s, MMS_FA then omniASR: Ashke 91/91%, Lutt Putt 81/100%, Oye Hoye 84/82%, Stay With Me 90/98%, Timeless 56/73%. On words MMS_FA is confident of, omniASR agrees within 0.1 s on 97, 99, 99, 96 and 89%.
Needs: Hindi and Punjabi words in their own script. In Roman letters Ashke failed (15% of lines). One Gemini text call wrote the script, 17-40 s a song at default thinking.
Its confidence numbers run lower than MMS_FA's (Ashke median 0.04 against 0.63), so the sure flag must be set again before it is used.
Gemini as the timer, tried too. Given the words and asked for times: 0-35% of lines within 0.3 s. gemini-3.5-transcribe with heard words matched to the given ones: 53-72% of MMS_FA's confident words within 0.1 s, 15-27% never matched.
Scripts: eval/lyrics/.cache/aligner-trial (git-ignored, aquib N's Mac).
2026-12-28T12:11:49+05:30 aquib N: linked decision D-162 (omniASR CTC 300M v2 replaces MMS_FA as the forced aligner)
2026-12-28T12:11:49+05:30 aquib N: omniASR replaces MMS_FA (D-162), on the dev's yes. Not committed. 881 tests pass. Real runs on 13 songs: script step 2-10 s, listening and aligning 9-27 s, peak up to 4.1 GB with many songs in one process. Loads and gives the same numbers on torch 2.7.1 (the server's). Not tried: the 4-CPU server, a real HTTP call, the real stem bucket. Next: the dev checks the songs by ear, then score and tune the sure cut-offs, Punjabi first.
2026-12-28T12:38:06+05:30 aquib N: Scored on 9 ear-checked parts (JET-270). Three faults found and fixed, not committed: Gemini wrote a Hindi song in Gurmukhi 2 times in 3 (now both scripts are tried and the better match kept); an unsure line jumped to the .lrc time (now only when more than 3 s away: Ashke 9% to 99%); a dropped word failed the song (words are numbered now). The parts still hold runs of evenly spaced guesses from the old aligner, so the baseline waits for those to be placed by ear.
2026-12-28T14:58:06+05:30 aquib N: Committed f2632b6 on feat/batch-6-lyrics, not pushed. Given lyrics: 95% of words within 0.1 s, averaged over 18 parts ticked by ear (even spread: 26%). Under 95%: 4 Kilo 62%, Timeless 88%, Heroine 89%, Lahe Lahe 90%, Yaar Rus Jave 92%. Many ticked times were first filled in by this aligner, so 95% may flatter it. Heard lyrics, LYRIC_FORCED_ALIGNMENT on: 864 of 1092 words on time (607 off), after a fix that keeps the aligner's times when Gemini puts the line within 1 s; Ashke went from 6 to 60 of 85. 173 of the 228 misses are wrong or missing words. A real request through the app in-process (sign-in stubbed) with La Bamba: 200 in 15 s, repeat from cache, 48 of 48 words on time. Not tried: the 4-CPU server, a real stitch with timedLyrics on real audio. 887 tests pass.
2026-12-28T14:58:26+05:30 aquib N: status: approved -> in_progress
2026-12-28T14:58:26+05:30 aquib N: status: in_progress -> review
2026-12-28T18:02:46+05:30 aquib N: Committed 0416d9d on feat/batch-6-lyrics, not pushed. Lyric lines were being lost four ways, found by ear on the eval songs: lines both lyric sheets left out are put back from the transcript; two sheets that spell a line differently (Bhojpuri) now confirm it; a transcript word of 8s or more is treated as a stall; the aligner cannot move a heard line more than 8s. TRANSCRIPT_VERSION 14, READ_VERSION 16. 897 tests pass. Known: 4 Kilo repeats a line near 3:05, Crazy Love is about 1.4s early at 0:53.
