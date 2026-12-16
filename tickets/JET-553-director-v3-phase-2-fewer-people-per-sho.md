---
id: JET-553
title: Director v3 phase 2: fewer people per shot, entrances and continuity between shots
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-16T18:08:39+05:30
updated: 2026-12-16T18:35:45+05:30
decisions: 
---

## Request

Stop shots from filling with people who pop in for no reason; make consecutive shots follow each other.

## Understanding

'A crowd' forces 4-6 named cast (directionV1.ts:33,144); no per-shot cap; shot 3 asked 1 person, QA counted 7 and it shipped. Cast changes shot to shot on the same set with no entrance (clips 8-10). Shot list has no continuity grammar (shotListV1.ts:552); each still is drawn alone against the plate; each still is told 'moment N of 34' (RenderPlanV1.ts:830). 21/34 clips failed clip QA and were stitched anyway. Assumption: caps are close 1 / medium 2 / wide 3 named, extras background only.

## Plan

1. Enforce the people cap in code after the shot list returns; crowd = extras, not named leads.
2. Shot N+1 gets shot N action, cast and screen direction; new people enter or are revealed; fixed eyeline side per pair per scene.
3. Store a per-scene blocking (who, where, who enters when) on the plan.
4. Later stills in a scene use the scene first still as reference.
5. Drop moment N of 34; verify the photo lead is in every section.
6. Cast/people/wardrobe failures redraw the still before filming; clips still failing after budget are reported, not silently shipped.

## Reason

—

## Related files

src/services/render/shotListV1.ts, directionV1.ts, renderPromptsV1.ts, renderOrchestratorV1.ts, src/models/RenderPlanV1.ts

## Acceptance criteria

No shot has more named people than its size allows; no named person appears mid-scene without an entrance; clip-check pass rate on the golden set rises from 13/34.

## Test steps

—

## Thread
2026-12-16T18:08:39+05:30 aquib N: created ticket, status: - -> open
2026-12-16T18:35:06+05:30 aquib N: Acceptance added by the user (2026-12-16): must not break the music-jetkreate-mobile build live in TestFlight. API changes additive only (no renamed/removed/retyped fields or routes); mobile/src grepped for every touched route and field before review.
2026-12-16T18:35:45+05:30 aquib N: status: open -> approved
2026-12-16T18:44:24+05:30 aquib N: Built (uncommitted). (1) people cap in code after the shot list: close/medium close 1, medium/medium wide 2, wide 3 named; lead first, then people the scene already showed; dropped tags become 'someone in the background'. Crowd option now 3-4 named + extras (id unchanged). (2) scene = section: anyone the section has not shown yet gets 'walks into frame' in shots wider than a close-up unless the line already gives an entrance; shot-list rules ask for pick-up-where-it-left-off, entrances, fixed screen side, people-per-shot. (4) a later still in a section with the same place and exactly the same people is drawn from that section's first still (two drawing waves). (6) still gate now redraws on wardrobe (all 12 Heroine wardrobe fails were real); the script supervisor's crew line names each shot shipped with flaws. Not built: (3) stored per-scene blocking, nothing would read it; entrances live in the shot lines. (5) 'moment N of 34' was a misread: it counts within a sceneIndex group (1-2 shots), left as is. TestFlight: no route or response shape changed; mobile only sends cast id 'crowd' (unchanged).
