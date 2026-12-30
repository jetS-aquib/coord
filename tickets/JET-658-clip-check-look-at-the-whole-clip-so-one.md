---
id: JET-658
title: Clip check: look at the whole clip, so one ending on the reference photo is caught
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-30T12:01:05+05:30
updated: 2026-12-30T12:30:30+05:30
decisions: 
---

## Request

Catch a clip that cuts to the person's reference photo in its last moments, and never let that part into a film.

## Understanding

JET-650 compares frames only up to the length the song needs (6.9 seconds for shot 33, 4.5 for shot 29). The rest of the clip is never looked at, though the cut can use it: it starts 0.5 seconds in, so it runs 0.5 past the checked part, and gaps are filled from a neighbour's ending. Shot 33 also fades into the photo instead of cutting, which the jump rule may miss. The rest of both clips is good, so filming them again would be a waste. Checked against the later batches on 30 December: none of them covers this. Batch 7's fewer camera moves should mean fewer jumps, but does not look at endings.

## Plan

1. Compare frames to the end of the clip. 2. A jump or photo inside the part the song needs: film again, as today. 3. Only after it: keep the clip, remember where the good part ends, and never use or show anything past it. 4. For the fade, compare the last frame with the reference photo when it differs a lot from the middle of the clip. The end point is saved on the clip, so longer holds (JET-569), re-cuts and edits (JET-607, 609) all respect it. 5. Clips shown while filming, and before-and-after takes (JET-614), stop at the same point if the apps can do it with what they already get; otherwise file it for Iris and mobile. 6. Tests, then run all 40 Heroine clips and the saved clips from JET-650 again.

## Reason

The dev opened a clip while the film was being made and it ended on the raw photo; in an earlier film this reached the final cut. In Heroine, 2 of 33 clips do it: shot 29 from 5.8 of 6.0 seconds and shot 33 from 7.6 of 8.0. The final cut of shot 33 stops 0.2 seconds before it.

## Related files

src/pipeline/qa/clipJumpV1.ts, src/pipeline/qa/clipCheckV1.ts, src/pipeline/assembly/subShotV1.ts, src/pipeline/assembly/timelineV1.ts, src/models/renderPlan/planTypesV1.ts

## Acceptance criteria

Shots 29 and 33 of Heroine are caught, with an end point before the photo shows. No other Heroine clip is flagged for the photo. The cut never uses footage past the end point. Neither clip is filmed again.

## Test steps

1. Film a short video, or open one filmed after this change, in Iris on the local server.
2. In the poll, a clip that ends on the raw photo has goodSeconds; the others do not.
3. The finished film never shows the photo. Opening that one clip still does, until JET-659 (Iris) and JET-660 (mobile) are built.

## Thread
2026-12-30T12:01:05+05:30 aquib N: created ticket, status: - -> open
2026-12-30T12:04:29+05:30 aquib N: status: open -> approved
2026-12-30T12:30:30+05:30 aquib N: status: approved -> in_progress
2026-12-30T12:30:30+05:30 aquib N: status: in_progress -> review
2026-12-30T12:33:42+05:30 aquib N: Committed as cb51897, not pushed.
