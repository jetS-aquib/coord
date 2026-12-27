---
id: JET-603
title: Cleanup 4: permanent names for shots and takes, and a saved timeline
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-25T02:52:13+05:30
updated: 2026-12-27T21:31:47+05:30
decisions: D-157
---

## Request

Lay the foundation for changing one moment of a finished video without rebuilding the rest.

## Understanding

A shot is known today only by its position, and the cut is worked out again at every stitch. Each shot and take gets a permanent id, and the edit (in and out points, order, join, which take) is saved and read by the stitch. clip.index and the /clips/:idx routes stay for current apps. Old plans get ids and a timeline when next opened. The saved cut must match today's cut exactly for an untouched film. One model per film stays enforced. Compatibility rule (dev's): additive only. The live TestFlight build and current Iris keep working unchanged: no route, field, director id or clip index changes meaning; new fields are optional and absent means today's behaviour; old plans still open, edit and undo. Code rules (dev's, 2026-12-26): simple code; a file opens with two or three lines saying what it does and why; a short JSDoc on each shared function; long history moves out of headers into requests; aim for under 400 lines a file; code sits in the folder of its layer; a split is its own commit that only moves code. Room for song versions: one song will have versions (remix, unplugged) and each version its films. Only the ids are prepared here; existing projects read as one song, one version, one film.

## Plan

1. shotId and takeId, filled in for old plans on read.
2. Move edits, undo, stills and overrides to ids; index remains as order and in the API.
3. Timeline document, versioned, in its own collection; the stitch reads it.
4. Keep the finished segments so an unchanged one is not rebuilt.
5. One place for takes instead of three.
6. Optional response fields only.
7. Before the above, split renderOrchestratorV1 (2,174 lines) into start, film, check, finish and change steps, RenderPlanV1 (931) by part, and the music video routes (1,444) by topic. Same exports and same addresses.
8. Optional songId and versionId on the plan, filled in on read for old ones.

## Reason

Timestamp edits, the editor and undo all depend on it.

## Related files

src/models/RenderPlanV1.ts, src/pipeline/planning/takesV1.ts, src/pipeline/planning/editsV1.ts, src/pipeline/assembly/stitchV1.ts, src/pipeline/assembly/subShotV1.ts, src/pipeline/run/renderOrchestratorV1.ts, src/pipeline/run/renderStateV1.ts, src/modules/musicVideo/musicVideoV1.routes.ts

## Acceptance criteria

Stitching an untouched film gives the same cut list as before; refilming one shot moves no other cut and rebuilds only its segment; an old plan still edits and undoes; mobile calls by index work. Depends on JET-600. The split commits change no test and no route; no file they leave behind is over about 400 lines, or the request says why.

## Test steps

Steps 1 to 3 film nothing.

1. In local Iris, open a finished film with lyrics, correct one line and save. When "Updating captions" finishes, the words changed and every cut is where it was.
2. Correct a second line. It finishes quicker, and the backend log says how many segments were "kept from before".
3. Open a film made before this change that has a shot filmed again, and press Undo: the old shot comes back.
4. Film one shot again (uses credits). Only that shot changes, no other cut moves, and the log says some segments were kept. Undo brings the first film back.
5. On the installed mobile app, open the same films: shots, takes count and undo look as before.
6. Run `npx vitest run src/modules/musicVideo/mobileBuild19.contract.test.ts`: the installed app's requests all pass.

## Thread
2026-12-25T02:52:13+05:30 aquib N: created ticket, status: - -> open
2026-12-25T02:53:04+05:30 aquib N: linked decision D-157 (One video model films a whole music video; models are never mixed)
2026-12-26T15:02:40+05:30 aquib N: Revised 2026-12-26 after the dev's feedback on the plan, before approval: adds splitting the render engine, plan model and routes, and ids that leave room for song versions.
2026-12-27T19:38:13+05:30 aquib N: status: open -> approved
2026-12-27T20:54:02+05:30 aquib N: status: approved -> in_progress
2026-12-27T20:57:32+05:30 aquib N: Split done first, as planned, code unchanged. The long history that sat in the three file headers is in git at 389e884 (git show 389e884:src/pipeline/run/renderOrchestratorV1.ts, and the same for src/models/RenderPlanV1.ts and src/modules/musicVideo/musicVideoV1.routes.ts). planTypesV1.ts is 413 lines, slightly over the 400 aim: it is one list of types with their notes.
2026-12-27T21:04:57+05:30 aquib N: Steps 1, 2 and 8 built, waiting for the commit yes. The plan field is songVersionId rather than versionId: a film's cuts already use versionId (feedback, versions/:versionId/use).
2026-12-27T21:12:44+05:30 aquib N: Step 3 built, waiting for the commit yes. An old film's cut is saved when one of its shots is changed or it is next joined, not when it is merely opened: working it out calls the video service.
2026-12-27T21:20:26+05:30 aquib N: Step 4 built, waiting for the commit yes. Parts are reused by the video service's own job id, which it keeps for 7 days (JOB_RETENTION_DAYS); after that a film's parts are all built once more. No change needed in video-processing.
2026-12-27T21:27:23+05:30 aquib N: Step 5 built, waiting for the commit yes. All of a shot's other takes sit in clip.takes. Undo, the takes count, billing reasons and the editor lookup go only by the ones an edit replaced, so nothing the apps read changes.
2026-12-27T21:31:47+05:30 aquib N: status: in_progress -> review
