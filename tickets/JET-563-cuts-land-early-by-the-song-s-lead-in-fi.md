---
id: JET-563
title: Cuts land early by the song's lead-in: first shot starts on the first downbeat, the edit starts at the song start
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-18T00:44:28+05:30
updated: 2026-12-18T01:46:50+05:30
decisions: 
---

## Request

Every render's cuts land early by however long the song runs before its first downbeat. Fix it without changing the API shape for any consumer (mobile TestFlight, Iris).

## Understanding

cutPlanV1 starts the first clip on downbeats[firstBar]. The stitch lays clips back to back from the audio window start (trim.startSeconds, or 0 with no trim), so every clip plays lead-in seconds before its startSeconds. Everything downstream (subShotV1 piece lengths by energy, graphicLayerV1 pieceStartsV1, the reel window, lyric lines per clip, singer per clip) reads startSeconds as song time, so all of it is off by the lead-in too. Nothing compensates anywhere. clipMapV1 (mobile's seek map) is cumulative video time and is already right. Assumption: stored plans are left as they are; only plans cut from now on change.

## Plan

1. cutPlanV1: the first clip of the song starts at 0 (the audio's start) and holds the lead-in, as long as it still fits the model's max; otherwise it stays on the downbeat (today).
2. applyTrimV1 unchanged: a trimmed window already starts its first clip at trim.startSeconds once clips are contiguous from 0.
3. Leave stored plans alone: re-cuts and re-stitches of old renders read their stored clips, so they come out the same.
4. Tests: first clip from 0 holds the lead-in; a lead-in that does not fit keeps the downbeat; trimmed windows unchanged.
5. Mobile and Iris: no field added, removed or renamed; only the first clip's startSeconds and musicalSeconds values move, on new renders.

## Reason

Measured on mvr_1797516753300_068dc8ce: clip 2 plays at 26.2 s against a planned 26.74 s. Across 60 stored plans the lead-in is 0.45 s median, 1.6 s p90, 3.6 s max; clips are otherwise back to back with no gaps. Broke lip sync (JET-560) outright and puts every beat cut early.

## Related files

src/services/render/cutPlanV1.ts, src/services/render/cutPlanV1.test.ts

## Acceptance criteria

A new render's clip 0 starts at 0 (or at trim.startSeconds); its cuts land on the downbeats they were planned on; old plans unchanged; API response shapes unchanged; suite at baseline.

## Test steps

—

## Thread
2026-12-18T00:44:28+05:30 aquib N: created ticket, status: - -> open
2026-12-18T00:45:25+05:30 aquib N: Built (uncommitted), at the person's request in chat ahead of approve. cutPlanV1: the first clip starts at 0 and holds the lead-in; the bar-shrink loop keeps it under the model max; if one bar plus the lead-in still does not fit it starts on the downbeat as before (ponytail: lead-in over ~5 s on an 8 s model). Nothing else compensated: subShotV1, graphicLayerV1 pieceStartsV1, the reel window, lyric lines and singers all read startSeconds as song time and are now right; clipMapV1 (mobile seek) is cumulative and unchanged in shape. API: no field added/removed/renamed; only clip 0's startSeconds/musicalSeconds (and maybe durationSeconds +1 s) move, on new plans. Stored plans untouched, so re-cuts/re-stitches of old renders are identical. Tests: 3 new in cutPlanV1.test.ts; typecheck clean; suite at baseline (13).
2026-12-18T01:46:50+05:30 aquib N: status: open -> approved
