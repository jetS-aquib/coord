---
id: JET-569
title: Soul: a performance map from the vocal, story shots that act, cuts that breathe, Google-first routing
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: open
created: 2026-12-18T02:50:45+05:30
updated: 2026-12-18T02:50:45+05:30
decisions: 
---

## Request

Make videos feel human: read how the vocal is performed (intensity, breaths, held notes) and let that drive acting notes, cuts and camera; story shots get a want and a small physical action instead of posing; compare Veo 3.1 Lite for B-roll on Google credits.

## Understanding

No flags (prompt and quality changes ship directly, D-134). No API change except optional plan fields. The performance map is one Gemini listen to the vocal stem, cached on the song read next to voices; falls back to the mix when no stem. Hard cuts and the finishing pass need JET-567. Veo 3.1 Lite is a paid comparison render first (Vertex, Google credits), not a default. Carries over open tracker items: blocking per scene, your photo lead in every section, golden set re-render.

## Plan

1. performanceMapV1 (song/): per line intensity 0-1, emotion, breath points, held notes, acting notes; cached on SongReadV1.
2. performance@1 prompt part (prompts/, skillsV1): acting notes replace 'sings with emotion'.
3. cutPlanV1: cut on breaths, hold long notes, fast cuts on the chorus lift; cinematographyV1: push in on rising intensity.
4. Story shots: a want + a small physical action, eyeline off camera unless performance, handheld breathing by default (promptBuildersV1, shotListV1).
5. Your photo lead in every section. (Blocking per scene moved to JET-649.)
6. Finishing pass and hard cuts on by default (via JET-567).
7. Veo 3.1 Lite adapter (src/providers/google) + one paid B-roll comparison; decision record either way.
8. Golden set: Heroine + 2 GMJ songs + Hindi/Bhojpuri/English, old vs new; scoreboard with scripts/rnd/analyzeVideo.ts.

## Reason

Stakeholders: every video feels robotic, AI humans performing. Scoreboard (docs/rnd/baseline.json): median shot 6.4 s vs 0.88 s in the reference, motion 7.6 vs 26.8, soft crossfades on every cut.

## Related files

src/pipeline/song/performanceMapV1.ts (new), src/pipeline/prompts/promptBuildersV1.ts, src/pipeline/direction/skillsV1.ts, src/pipeline/planning/cutPlanV1.ts, src/pipeline/planning/cinematographyV1.ts, src/pipeline/planning/shotListV1.ts, src/providers/google/ (Veo adapter)

## Acceptance criteria

On two songs, new vs old commit: median shot length down, motion score up on analyzeVideo.ts, and a stakeholder watch says it feels performed, not posed.

## Test steps

—

## Thread
2026-12-18T02:50:45+05:30 aquib N: created ticket, status: - -> open
