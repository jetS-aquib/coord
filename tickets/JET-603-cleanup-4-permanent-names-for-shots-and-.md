---
id: JET-603
title: Cleanup 4: permanent names for shots and takes, and a saved timeline
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: open
created: 2026-12-25T02:52:13+05:30
updated: 2026-12-25T02:53:04+05:30
decisions: D-157
---

## Request

Lay the foundation for changing one moment of a finished video without rebuilding the rest.

## Understanding

A shot is known today only by its position, and the cut is worked out again at every stitch. Each shot and take gets a permanent id, and the edit (in and out points, order, join, which take) is saved and read by the stitch. clip.index and the /clips/:idx routes stay for current apps. Old plans get ids and a timeline when next opened. The saved cut must match today's cut exactly for an untouched film. One model per film stays enforced. Compatibility rule (dev's): additive only. The live TestFlight build and current Iris keep working unchanged: no route, field, director id or clip index changes meaning; new fields are optional and absent means today's behaviour; old plans still open, edit and undo.

## Plan

1. shotId and takeId, filled in for old plans on read.
2. Move edits, undo, stills and overrides to ids; index remains as order and in the API.
3. Timeline document, versioned, in its own collection; the stitch reads it.
4. Keep the finished segments so an unchanged one is not rebuilt.
5. One place for takes instead of three.
6. Optional response fields only.

## Reason

Timestamp edits, the editor and undo all depend on it.

## Related files

src/models/RenderPlanV1.ts, src/pipeline/planning/takesV1.ts, src/pipeline/planning/editsV1.ts, src/pipeline/assembly/stitchV1.ts, src/pipeline/assembly/subShotV1.ts, src/pipeline/run/renderOrchestratorV1.ts

## Acceptance criteria

Stitching an untouched film gives the same cut list as before; refilming one shot moves no other cut and rebuilds only its segment; an old plan still edits and undoes; mobile calls by index work. Depends on JET-600.

## Test steps

—

## Thread
2026-12-25T02:52:13+05:30 aquib N: created ticket, status: - -> open
2026-12-25T02:53:04+05:30 aquib N: linked decision D-157 (One video model films a whole music video; models are never mixed)
