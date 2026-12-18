---
id: JET-568
title: Lip sync v2: measured sync, performance takes, hard cuts, lipSync engine step (Seedance today)
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: open
created: 2026-12-18T02:50:43+05:30
updated: 2026-12-18T13:04:16+05:30
decisions: D-139, D-141
---

## Request

Make lip sync land on Seedance: fix the timing chain, measure sync instead of asking Gemini to score it, film each sung block as one long take the edit cuts into, and leave a seam so Kling or another lip-sync model can be added later without touching the pipeline.

## Understanding

Opt-in stays through the existing lipSync?: boolean; off = today's plan exactly, mobile never sends it. Only additive response field: clip.sync {engine, offsetMs, confidence, passed}. Depends on JET-566 (av-offset) and JET-567 (hard-cut hint); steps that need them wait. Assumptions to confirm in a probe: Seedance 2.5 holds sync over a 10-15 s take; whether its output carries an audio track we can align on. No second engine is written now: the seam is a resolver step plus clip capabilities (src/providers, ClipCapsV1).

## Plan

1. Slice from the final EDIT_V2 timeline; cache keyed on (stem, editStart, duration), never a stale URL; WAV with accurate seek, not MP3.
2. 0.5 s pre-roll on the slice; the edit trims in-point by pre-roll + measured offset (both directions).
3. ffprobe the returned clip: real duration and fps, never assumed.
4. Sync gate = av-offset |offset| <= 80 ms after correction; Gemini keeps singer/likeness/closed-mouths checks only.
5. Performance takes: one 10-15 s Seedance take per sung block (one singer); planned clips share takeId + in-point; EDIT_V2 cuts into the take, Omni cutaways between.
6. Hard cuts into and out of singing shots (JET-567 hint).
7. lipSync step in stepsV1/modelResolverV1 + catalog row 'seedance-native'; clip.sync stored.
8. 30 s duet probe, then a full song; then JET-565 can be undone in Iris.

## Reason

JET-560 render mv_1797536590266_bd6bo3: words missed even where Gemini passed the shot. The 5 s probe scored 9/10, so the model can do it; our timing chain loses it. Extends JET-560, which stays paused until this passes.

## Related files

src/pipeline/performance/lipSyncV1.ts, src/pipeline/assembly/stitchV1.ts, src/pipeline/assembly/subShotV1.ts, src/pipeline/planning/cutPlanV1.ts, src/pipeline/planning/shotListV1.ts, src/pipeline/qa/verifyV1.ts, src/services/models/stepsV1.ts, src/services/models/modelResolverV1.ts, src/models/RenderPlanV1.ts

## Acceptance criteria

30 s duet on Seedance with lip sync on: every singing take measures |offset| <= 80 ms after correction and the words land when watched; the same render with lip sync off gives the same plan as before.

## Test steps

—

## Thread
2026-12-18T02:50:43+05:30 aquib N: created ticket, status: - -> open
2026-12-18T02:50:57+05:30 aquib N: linked decision D-139 (Lip sync is measured, not judged: av-offset gates sync, sung blocks are filmed as long takes, and the engine is a resolver step (Seedance now, Kling later))
2026-12-18T13:00:45+05:30 aquib N: Revised plan after JET-566 measurement (0672057). Facts: Seedance re-sings our vocal and its timing wanders inside 8 s (steady offsets of 150-250 ms, jumps of 400 ms to 1 s); on Bhojpuri it re-ordered words, on a sparse English vocal it did not sing; in sync as filmed: 37% GmjHindi, 0% Heroine, 0% Rhythm, 25% Lutt Putt. So long 10-15 s takes would drift more, not less; hard cuts and the 0.2 s crossfade were not the cause (EDIT_V2 already cuts hard). New plan: 1. After each singing take, run syncCheckV1. 2. Shift the clip in-point by the take's measured steady offset (clip late = start later; 0.5 s pre-roll on the slice lets early clips shift too). 3. The edit uses only in-sync seconds of a take; the rest becomes cutaway (Omni) or one retake. 4. clip.sync {engine, offsetMs, usableSeconds} stored, additive. 5. Bake-off first (batch 15): Seedance vs a dedicated lip-sync model that redraws the mouth on our own audio (Kling lip-sync, Sync), on the same 4 songs, as one adapter behind the resolver step; needs a visual sync check for that engine. Dropped: performance takes of 10-15 s, JET-567 hint. Steps 1-4 are about 1 day; step 5 needs your OK for spend.
2026-12-18T13:04:16+05:30 aquib N: linked decision D-141 (Lip sync parked until we have a dedicated lip-sync model; code and requests kept)
2026-12-18T13:04:17+05:30 aquib N: Parked 2026-12-18 by the dev: lip sync waits for access to a dedicated lip-sync model (Seedance in sync 0-37% across 4 songs, see JET-566). Code stays (lipSync is opt-in, off by default); revisit then.
