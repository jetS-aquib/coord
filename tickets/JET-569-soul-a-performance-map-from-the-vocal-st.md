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

Make videos feel human: read how the vocal is performed (intensity, breaths, held notes) and let that drive acting notes and cuts; people in story shots want something instead of posing.

## Understanding

Revised 2026-12-29 after batches 4 to 6. Already built elsewhere, so taken out: hard cuts on the beat (EDIT_V2), how each action starts and ends and where people stand (JET-649), and the full picture set (JET-648). Dropped: Veo for story shots, because one model films the whole video (D-157). Changed: no handheld camera by default. In 105 saved clips, a moving camera jumped to another picture in 11 of 56 and a still one in 1 of 49 (JET-650), so intensity should come from acting and cuts first, and from camera moves only where they matter.

The performance map is one Gemini listen to the vocal track, kept beside the voices (JET-631), and with the person's lyrics when they gave their own (JET-629). Singing shots are not in the scene plan yet, so their acting notes come from here. No flags, no API change except optional plan fields.

## Plan

1. performanceMapV1 (song/): per line intensity 0-1, emotion, breath points, held notes, acting notes. Uses the word times we now store.
2. Acting notes replace 'sings with emotion' in the performance prompt.
3. cutPlanV1: cut on breaths, hold long notes, faster cuts on the chorus lift.
4. Story shots: what the person wants, and eyes off camera unless they perform. Added to the scene plan, not a new call.
5. The person's own photo leads in every section.
6. Compare on three songs, old and new, marked blind, and count jumps too.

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
2026-12-29T17:13:48+05:30 aquib N: Revised before approval, 2026-12-29: Veo dropped (D-157), no handheld by default (JET-650 numbers), hard cuts and action planning taken out because they are built.
