---
id: JET-264
title: Lyrics: words show up before they are sung, lines break mid-phrase, and Hindi comes back without punctuation or proper Hinglish
from: music-jetkreate-backend
to: video-processing-backend
filed_by: aquib N
status: done
created: 2026-11-08T16:35:25+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: 
closed: 2026-12-07
---

## Request

Get lyrics in two cheaper steps instead of today's several Gemini audio calls: Gemini writes the text once (proper lines, punctuation such as !, Devanagari plus Hinglish spelling), and a local forced aligner times every word against the vocal stem. Captions should land on the sung word, the way a studio lyric video does.

## Understanding

Today: GeminiModel.transcribe sends the mix AND the vocal stem in parallel, each up to 3 attempts, using audioTranscriptionConfig {wordTimestamp, mode VERBATIM}. Every word's time comes from Gemini's own timestamps. Lines are rebuilt from those times by _lines (gap or end of sentence). Hindi is romanized letter by letter by transliterator.py. What I think causes each complaint: (1) words early: Gemini audio timestamps are approximate, not measured onsets, and lyric_wave also brings each line in up to 600 ms early on purpose (caption_style_renderer.py ~3285); (2) lines break mid-phrase ('I remember the / prison of all memories and I'm'): _lines splits on timing gaps, not on the lyricist's lines; (3) no '!' and poor Hinglish: VERBATIM mode transcribes, it does not write lyrics. The web team's better Hindi lyrics seem to come from asking Gemini to WRITE the lyrics in a prompt, but I found no such prompt in creater-ai-*, iris or the frontend; they may be running it by hand. Assumptions to check in the spike: torchaudio's MMS_FA (installed, torch 2.14 / torchaudio 2.11) aligns sung Hindi and English on the Demucs stem within ~100 ms on CPU in seconds, not minutes; MMS_FA takes romanized text, so the Hinglish line is exactly its input. This also replaces the separate per-song Hinglish call in the uncommitted JET-263 work.

## Plan

1. SPIKE first, no product change: on 'Lutt Putt Gaya' (Dunki), the chai-tapri Hindi song and 'Stay With Me', measure word-onset error and CPU time for (a) today's Gemini timestamps and (b) MMS_FA on the vocal stem, against ~30 hand-marked onsets per song. Go on only if (b) is clearly better and under ~20 s per 4-minute song.
2. One Gemini call with a PROMPT (not audioTranscriptionConfig) on the vocal stem (or the mix when there is no stem): returns lines as the song is written, each with Devanagari text (or English), a Hinglish romanization (English loanwords in English) and natural punctuation. JSON schema, temperature 0, one retry. Drops the mix+stem pair and the 3-attempt loop.
3. Forced alignment: MMS_FA aligns the romanized lines to the stem and gives a start and end for each word. A line it cannot align (low score) keeps Gemini's timing for that line only.
4. Line breaks come from Gemini's lines, not timing gaps; a line too long for the frame is split at a phrase boundary.
5. Captions: the line enters at most ~150 ms before its first word (today 600 ms), and the highlighted word changes on its aligned onset.
6. Behind LYRIC_ENGINE=gemini_aligned so the existing gemini/whisper paths stay as they are; bump TRANSCRIPT_VERSION.
7. Tests for the prompt parsing, the alignment fallback and line breaking; a small fixture with known onsets.

## Reason

Captions that land before the word is sung, and lines cut mid-phrase, are the first thing that makes a lyric video look amateur. The current path also pays for 2-6 Gemini audio calls per song.

## Related files

app/processors/lyrics/gemini_transcriber.py,app/processors/lyrics/lyric_extractor.py,app/processors/lyrics/caption_style_renderer.py,app/processors/lyrics/transliterator.py,app/services/transcription.py

## Acceptance criteria

On the three test songs: median word-onset error under 100 ms and no word shown more than 200 ms before it is sung; lines break where the lyric does; Hindi lines carry punctuation like '!' and Hinglish such as 'kya scene hai'; one Gemini audio call per song instead of 2-6; lyric time per song no slower than today.

## Test steps

1. Render 'Lutt Putt Gaya' with captions on.
2. Scrub through a chorus frame by frame: each word should highlight as it is sung, never visibly before.
3. Lines should read as the song is written; no line ending on 'and I'm' or 'the'.
4. Hindi captions show punctuation and Hinglish spelling (scene, walk, baby).
5. The Python log shows one Gemini call for the song plus an 'aligned N/M words' line.

## Thread
2026-11-08T16:35:25+05:30 aquib N: created ticket, status: - -> open
2026-11-08T16:41:28+05:30 aquib N: status: open -> approved
2026-11-08T16:53:53+05:30 aquib N: Spike (Stay With Me 4m, Oye Hoye Kya Scene Hai full .aac; Lutt Putt Gaya not on this machine). (1) Per-word timing is NOT the problem: Gemini's word starts agree with MMS_FA on the vocal stem within a median 26-31 ms, 92-97% within 200 ms. (2) The real cause of 'words before they are sung' is line grouping: today's gap-based _lines makes lines up to 7.8 s (Stay With Me) and 27.6 s (chai), so a word sits on screen before it is sung for a median 1.7 s / 2.9 s, >3 s for 22% / 49% of words. Lines written by a Gemini prompt cap at 3.8 s / 5.0 s: >3 s drops to 1% / 3%. (3) The prompt call's text is much better: 'Oye hoye kya scene hai! / Teri walk mein taan hai,' vs today's merged Devanagari with mishearings. A few mishearings remain on both sides. (4) Cost: today 45-78 s and 3-5 Gemini replies per song; B is one 17-20 s Gemini call plus MMS_FA (1.2 GB model download once, 7-12 s CPU on a Mac for a 4-min song). MMS_FA word scores are not a usable fallback signal (a third score under 0.3 but still agree with Gemini on timing). The ticket's go rule ('(b) clearly better on timing') is not met on timing; it is on lines and text. Needs a call from the dev on how to time the prompt's words.
2026-11-08T17:05:59+05:30 aquib N: Built with Gemini only, no new model on the VM (dev's call: no MMS_FA). Today's transcribe calls stay as the clock (word times, D-073 coverage); one gemini-3.6-flash prompt call runs in parallel and writes the lyric sheet (lines, punctuation, per-word Devanagari + Hinglish). Each sheet word takes the time of the transcript word it matches (difflib on rule-romanized keys); unmatched words go beside their neighbour, max 0.6 s each; under 50% matched, the sheet is ignored and today's output stands. Hinglish reaches captions through transliterate(known=) (the JET-263 lookup, kept for this). lyric_wave entry lead 600 -> 150 ms. READ_VERSION 3 -> 4 (sections come from lines), TRANSCRIPT_VERSION 3. Measured end to end: words on screen >3 s before sung 49% -> 1% (chai), 22% -> 3% (Stay With Me); median timing vs the forced aligner -32 / -21 ms. Not met: 'no word >200 ms early' — 17% / 4% of words, from Gemini's own clock squashing a phrase into 0.1 s words on some runs; only a local aligner fixes that. Gemini calls per song: today's 3-5 plus 1 sheet call, in parallel, so no extra wall time. Lutt Putt Gaya not tested (not on this machine).
2026-11-08T18:23:57+05:30 aquib N: Round 2, measured against published lyrics (chorus only: the user's file is a different version, its verse differs). (1) Words: the sheet alone invented plausible words ('tashan' for taan, 'jaave' for jaan), 64-79%. Giving it the transcript as evidence: 80-94% over a dozen runs. Remaining: 'taan' is heard as 'jaan' by every Gemini transcript and ~90% of sheets — no Gemini-only fix found. Tried and dropped: Google Search grounding (model never searched), stem in 30s pieces, 3.8 Flash, 3.1 Pro (91%, 2x slower). (2) Sync: captions were rebuilt from a flat word list (pause/42-char rules) and the renderer only had SRT text, so a whole caption appeared at once. Now with lyric_engine=gemini each sheet line is one caption (cut evenly at a comma only past two rows), and golden_script reveals each word at its sung time (word_starts carried from processed captions to the renderer). Verified by burning a preview: words appear as sung. Sheet used only if 80% of words match the transcript.
2026-11-08T23:48:27+05:30 aquib N: Lutt Putt Gaya render (transcript cached 23:20, storage/transcripts/7492370a…json): Gemini's transcribe call returned 56 words for a 3:43 song, 14 lines, nothing between 10s and 108s or between 138s and 196s, and its first line placed at 0.5s over the instrumental intro. It transcribed the mix, not a vocal stem (transcription_audio = the mp3). The sheet is timed from that transcript and dropped below 80% match, so captions fell back to the 56 words — hence 'one or two lines at the start, then nothing'. The truncation guard (<3 words/min) does not catch 15 words/min. Web team's video of the same song: Roman Hinglish lines with , ! ..., the whole song covered. Proposal (not built, waiting on the dev): make the prompt sheet the source of text AND line times, and the transcript only an optional word-level refinement where it agrees; gate lines on the vocal stem; one Gemini audio call per song.
2026-11-09T00:15:56+05:30 aquib N: Follow-up filed as JET-265: the sheet becomes the source of text and line times, so a short transcript can no longer wipe out the lyrics.
2026-11-09T02:05:06+05:30 aquib N: status: approved -> in_progress
2026-11-09T02:05:06+05:30 aquib N: status: in_progress -> review — Committed in 769d6bf together with JET-265 (same files). Lines from the lyric sheet, per-word reveal in golden_script.
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
