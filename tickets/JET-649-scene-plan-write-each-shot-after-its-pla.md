---
id: JET-649
title: Scene plan: write each shot after its place is drawn, with where things are, the light, the ground and how the action starts and ends
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-29T14:35:12+05:30
updated: 2026-12-29T15:05:44+05:30
decisions: 
---

## Request

Plan what realism means for each scene instead of general words: where seats and doors are and which way they face, mud, dust, trees, light and reflections, and how an action starts and ends.

## Understanding

Covers three parts of the plan as one piece of work, because one planning call answers all three: the scene plan, shots written after the places are drawn, and specific words in place of fixed ones. One call per scene looks at the drawn pictures. The still gets the full detail; the clip gets only what moves, because longer clip prompts did not help in JET-624. It replaces the fixed light, background and body lines (lightingPlanV1, worldMovesV1, physicalityV1) and keeps them as the way back if a call fails. Takes over 'blocking per scene' from JET-569. Weak spots seen in the test: a book shown open first had no red cover, so it changed colour, and today's way did better there; one night forest came out as day; one car clip jumped to another view; without a rule the plan forgot the driver. Not separated in the test: how much comes from the plan and how much from the pictures. Needs the full picture set request.

## Plan

1. scenePlanV1: one call per scene with its place, prop and crowd pictures. Answers layout, camera view, opening frame, light, action, background movement, body and ground.
2. Order: story, pictures, scene plan, stills, clips. The call sheet still shows before spending.
3. Rules from the test: everyone the scene names is in the opening frame, a moving vehicle has its driver, people sit the way their seat faces, touch only what is in the picture, the hour is said first, an object is shown so that its look does not change.
4. An action starts and ends inside the clip. Relax 'no objects in hands' only for an action the plan gives a start and an end.
5. Continuity between shots of a scene uses the same layout.
6. Repeat the six scenes and three songs, old against new, including time and cost. Seedance only with the dev's yes.

## Reason

Blind test on 29 December, 6 scenes, 3 takes each way, Omni, marked by the agent only: no mistake in 10 of 18 clips against 3 of 18 today, bad mistakes in 3 against 7. The dev has still to mark them. Best gains: the market road, the forest by day and the train aisle.

## Related files

src/pipeline/planning/shotListV1.ts, cinematographyV1.ts, shotsOnClipsV1.ts, src/pipeline/casting/stillBriefV1.ts, src/pipeline/generation/clipsV1.ts, src/pipeline/run/callSheetStepV1.ts

## Acceptance criteria

On the six scenes the dev marks clearly fewer mistakes than today, and the book shot is no worse. No clip prompt is longer than today's limit. A failed plan call leaves the film as it is today.

## Test steps

—

## Thread
2026-12-29T14:35:12+05:30 aquib N: created ticket, status: - -> open
2026-12-29T15:05:44+05:30 aquib N: status: open -> approved
2026-12-29T15:10:02+05:30 aquib N: The dev's own blind marks, 29 December: the new way had no mistake in 8 of 18 clips against 3 today, and bad mistakes in 5 against 9. Better: train, car, book, market. Forest by night: no difference. Forest by day: worse (0 good of 3, against 2 of 3 today). This replaces the agent's marks in Reason, which had the forest by day as a gain and the book as a loss. So the forest scenes must be looked at first when this is built, and must be no worse than today.
