---
id: JET-270
title: A fixed set of 40+ songs with synced .lrc references, and one script that scores the Gemini lyrics path on all of them
from: video-processing-backend
to: video-processing-backend
filed_by: aquib N
status: review
created: 2026-11-09T01:38:53+05:30
updated: 2026-12-28T18:33:36+05:30
decisions: 
---

## Request

Stop tuning lyrics one song at a time; measure every change on a fixed song set

## Understanding

Revised 2026-12-28 for batch 6 of the music video plan. The scoring script and 5 draft songs exist already; what is missing is checked songs and a score for word times. New target: 20 checked songs instead of 40+, measured before and after batch 6. It must score two cases: words as heard, and right lyrics given (the batch's 95% within 0.1 s). Each song also says who sings and which echoes are there, so music-jetkreate-backend can score singers and echoes against the same file (JET-631).

Songs: the 16 already on the dev's Mac, plus 4 from the Epidemic catalogue the app already uses. The dev said on 2026-12-28 to use whatever songs we have access to. The 16: GmjHindi-Song3, Tu Mil Jaaye, Lutt Putt Gaya, Oye Hoye, Sajan Sajan remix, Zaaya, Heroine, Sent Gamkauwa, Lahe Lahe, 4 Kilo, Vaaru Tori, Ashke, Rhythm is a prancer 4 Indian 2, Timeless, Stay With Me, La Bamba. The 4 are picked to fill gaps: Punjabi, rap, duet.

Assumptions: words are checked for the whole song, but 0.1 s word times, singers and echoes only for one 30-second part per song, because that is slow work by ear. The draft times come from the aligner being tested, so a person must listen and move them, or the test marks its own homework. Audio never goes into git. No production code changes.

## Plan

1. Done: score.py, lyric_eval.py, 5 draft songs.
2. Tests first, then the score for word starts within 0.1 s, and a mode where the right lyrics are given.
3. Add the 15 other songs with draft words, and draft times, singers and echoes for a 30-second part of each.
4. A simple local page that plays each part slowly, so the dev can move a word, change a singer or mark an echo.
5. The dev checks the 20 parts by ear.
6. Save baseline.json before any batch 6 change; run again after JET-628 and JET-631.

## Reason

Each fix (D-073, JET-264, JET-265) made one song work with no way to see what it did to others; story writing and direction depend on lyric quality

## Related files

scripts/lyric_eval.py,eval/lyrics/score.py,eval/lyrics/songs.json,eval/lyrics/README.md,tests/test_lyric_eval_score.py,.gitignore

## Acceptance criteria

Score tests pass; 20 songs have checked words and a checked 30-second part; one command prints words right, words within 0.1 s, and the songs that miss; the before numbers are saved.

## Test steps

1. Run `.venv/bin/python -m pytest -q tests/test_lyric_eval_score.py`: 27 pass.
2. Run `.venv/bin/python scripts/lyric_eval_check.py` and open http://localhost:8765: all 20 songs show as checked.
3. Play Tu Mil Jaaye 2:49-2:58 and 4:29-4:40: each line lights up as it is sung.
4. Run `.venv/bin/python scripts/lyric_eval.py --given aligner --compare eval/lyrics/baseline-given-aligner.json` (about 4 minutes, no Gemini calls): about 94-95% of words within 0.1 s, no regressions.

## Thread
2026-11-09T01:38:53+05:30 aquib N: created ticket, status: - -> open
2026-11-09T01:46:48+05:30 aquib N: Harness built (uncommitted): eval/lyrics/{score.py,songs.json,README.md,refs/}, scripts/lyric_eval.py, tests/test_lyric_eval_score.py (14 pass, suite 647). Plumbing verified on Lutt Putt with a throwaway ref (deleted): 2 reads 2.9 min cold, 1.6 min with the cached stem; --set applies and rejects unknown names; --compare prints deltas and regressions. Blocked on references: no .lrc is committed yet; songs.json seeds 3 songs with local paths. Baseline waits on the JET-264/265 commit.
2026-11-09T01:59:42+05:30 aquib N: Sources: lyrics from LRCLIB (lrclib.net, free open API, synced) via new scripts/lyric_eval_fetch.py (closest-duration hit, Gemini text-only romanization to Hinglish, rules as fallback); audio from the app's own GCS uploads (gs://jetkreate/project_live/audio/, ~34 named files, most full songs are repeats; ik-vaari-aa, gehra-hua, lahore, love-me-like-you-do, saagar-kinare are 13-40s clips, no usable ref). 4 draft refs pulled: lutt-putt-gaya, oye-hoye-kya-scene-hai, stay-with-me-akcent, timeless-the-weeknd. First (dirty, JET-265) numbers: word acc Lutt ~0.72 after ref fix, Oye 0.67, Stay 0.65-0.93, Timeless 0.60 (line recall 0.31, to investigate). Drafts still need hand-checking (Lutt's LRCLIB file has no 'dhum chik pak dhum').
2026-11-25T12:58:04+05:30 aquib N: JET-443 (Demucs off the song-read path) is gated on this eval set: needs ~12 refs, baseline.json, and --no-stem-cache in scripts/lyric_eval.py so timings include separation.
2026-12-28T00:48:00+05:30 aquib N: Revised for batch 6 before approval: 20 songs instead of 40+, word times to 0.1 s, singers and echoes marked. The scoring script stays as built.
2026-12-28T00:51:31+05:30 aquib N: status: open -> approved
2026-12-28T01:21:32+05:30 aquib N: Built, not committed: word-time score (0.1 s), --given even|aligner, --draft, the checking page (scripts/lyric_eval_check.py), 16 songs with draft words. Open: the dev checks the songs by ear; 4 Epidemic songs to pick (the track list needs a signed-in user); baseline.json after that, and the script refuses it before. Ashke's LRCLIB times are 19.7 s off in verse one.
2026-12-28T14:58:07+05:30 aquib N: Tools and 20 songs committed 3cfb6a8 on feat/batch-6-lyrics, not pushed. 18 of 20 thirty-second parts are ticked by ear; Stay With Me and Sent Gamkauwa are not. The whole-song words of 15 songs are still drafts, so no baseline.json: the script refuses it. Ashke's line times were corrected (words untouched). Many other drafts have line times over 0.5 s out. The page now highlights the line being sung and can skip ahead.
2026-12-28T18:31:38+05:30 aquib N: Dev called the ear review done on 2026-12-28: draft marks cleared on 4 Kilo, Sent Gamkauwa, Tu Mil Jaaye; Tu Mil Jaaye part ticked. Baselines saved on 0416d9d, not committed yet. App's own reads (3 runs, 20 songs): word accuracy 0.785, line recall 0.712, words within 0.1 s 0.777. Right words given: 0.945 within 0.1 s with the aligner (target 0.95; 14 of 20 songs reach it), 0.319 spread evenly. Draft part times came from the aligner before ear checks, so 0.945 may flatter it. Known gaps: 4 Kilo needs a Bhojpuri speaker, Ashke a Punjabi speaker; last line-time corrections were not confirmed by ear.
2026-12-28T18:33:36+05:30 aquib N: status: approved -> in_progress
2026-12-28T18:33:36+05:30 aquib N: status: in_progress -> review — Committed 3cfb6a8 and 86ee3a4 on feat/batch-6-lyrics, not pushed. 20 songs reviewed, baselines saved.
2026-12-28T18:55:59+05:30 aquib N: Newer Google models tried on the 20 songs, one run each, against baseline.json (3 runs). Word accuracy: now 0.785; lyric sheet by gemini-4-carbon 0.745; transcript by gemini-transcribe-1 0.723. Ignoring word splits, spelling variants and oh/na sounds (scratch script): 0.883 / 0.874 / 0.874, so no overall gain. The references began as drafts from the current models, which favours them. Carbon was better on Timeless (0.67 to 0.83) and, ignoring spelling, 4 Kilo (0.57 to 0.72), worse on Do This Everyday and Sajan Sajan. Carbon sheets cost about 0.40 USD a song against 0.09, and 72 s a call against 38 s. No code changed.
2026-12-29T00:48:43+05:30 aquib N: Carbon only for unreliable songs: tried, not adopted. Carbon's gain on Timeless is real (0.83 in 4 of 4 reads, against 0.66-0.70 now) but no signal finds such songs: disagreement between the two lyric sheets flags 4 Kilo (0.26) and Sent Gamkauwa (0.24), and gives Timeless 0.06, the same as Heroine and Lutt Putt. Carbon on 4 Kilo: 0.72-0.76 against 0.50-0.67 ignoring spelling, but line recall 0.06-0.11 against 0.23-0.34; Sent Gamkauwa: no gain. Dev confirmed Rhythm Is a Prancer sings prancer: 8 lines fixed, that song re-read and put into the three baselines (overall 0.785, words within 0.1 s 0.784). Not committed.
2026-12-29T00:58:18+05:30 aquib N: Song read audit, 2026-12-29, all run or measured: (1) a read whose transcription failed is cached with no sections, and the music backend keeps it for good; (2) when Gemini fails, Whisper's words are cached as Gemini's and nothing says so; (3) a stitch more than 24 h after the read transcribes again and gets other words (57% of lines the same in words and start), and a correction can then burn beside the line it corrects; (4) the vocal stem is 23-25 ms late on 17 of 20 songs, all MP3 (encoder delay kept by the separator), so the aligner's times and lip sync are late by it; (5) lines on which two other readings agree are right 87% of the time, the rest 39%, and we tell nobody which are which. Consensus of 5 readings gains only 0.005. Nothing fixed yet.
