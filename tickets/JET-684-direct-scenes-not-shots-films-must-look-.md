---
id: JET-684
title: Direct scenes, not shots: films must look crafted, not prompted
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2027-01-02T17:28:02+05:30
updated: 2027-01-02T18:05:02+05:30
decisions: D-177
---

## Request

The person watched mvr_1798885182463_855a8e39 (Lutt Putt Gaya, Omni hero, 33 shots). The story idea was good, but the film had no emotion, no real interaction, and weak direction and camera work. Fix the planning so the story's moments reach the screen.

## Understanding

The story is lost between the script and filming, not by Omni. The winning envelope the story turns on is in none of the 33 prompts. Both leads share 6 of 33 shots. The camera moves rotate in a fixed order. 23 of 33 shots last 7.9 s. Causes: shotListV1 bans hands, held objects and two people in a close shot; shotGrammarV1 and shotFramingV1 choose size and move before the action is known; scenePlanV1 rewrites acting as body mechanics; no check asks whether a shot tells its story moment. Omni test: 6 directed moments, 2 takes each. Handover, playful shove, fading grin, ticket in passport and the final look were all there in both takes, and 3 shots inside one 8 s clip worked 2 of 2. Judged by Claude from one frame per second. Assumptions: Omni story shots only; singing shots, Seedance, prices, clip count, Iris and mobile stay as they are. Not yet known: whether the same words work on Seedance, which shares the shot list.

## Plan

Full plan: ~/Documents/jetkreate-rnd/directed-scenes-2027-01/plan.md. First batch is 1 to 6; 7 and 8 come after the filmed comparison.
1. Script: each scene names who is there, what one does to the other, what changes in them, and the object and who holds it.
2. Shot list picks size, angle and move for a reason, from the director's own style; clip times stay on the beat.
3. A clip may hold 1 to 3 shots (both people, detail, reaction), replacing zoom cuts; planned cuts are not counted as faults.
4. Lift the bans on hands, objects and two people in a close shot; drop the compulsory background line.
5. The opening still shows the feeling before, and the clip plays the change.
6. Two story checks: retell the story from the shot list and rewrite missing moments once; after filming, does the clip show its moment, one retake.
7. Tone follows the song, and the hook gets one returning act.
8. Clothes change only when a day passes; story objects are drawn outside and inside.
A decision record replaces the parts of D-034 and D-046 that choose the camera by arithmetic.

## Reason

The goal is films that look crafted. Today a good story idea reaches the viewer as posed single portraits.

## Related files

src/pipeline/direction/scriptV1.ts, src/pipeline/direction/treatmentV1.ts, src/pipeline/planning/shotListV1.ts, shotGrammarV1.ts, shotFramingV1.ts, continuityV1.ts, scenePlanV1.ts, planScoreV1.ts, src/pipeline/prompts/promptBuildersV1.ts, src/pipeline/assembly/subShotV1.ts, src/pipeline/qa/clipJumpV1.ts, clipCheckV1.ts

## Acceptance criteria

Plans for this song and two others: every story moment has a shot, and a blind reader can retell the story from the shots alone. Then the same story filmed again on Omni at 720p, and the person prefers it to mvr_1798885182463_855a8e39. Singing shots and Seedance prompts unchanged, or any change shown and agreed. The live mobile build still works.

## Test steps

—

## Thread
2027-01-02T17:28:02+05:30 aquib N: created ticket, status: - -> open
2027-01-02T17:29:45+05:30 aquib N: status: open -> approved
2027-01-02T18:05:02+05:30 aquib N: linked decision D-177 (The action chooses the camera, not its place in the section)
2027-01-02T23:24:26+05:30 aquib N: Steps 1 to 6 committed as 59d3470, not pushed. New film accepted for now; its remaining faults are listed in the handoff note and come later. Steps 7 and 8 not started.
