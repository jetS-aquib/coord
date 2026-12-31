---
id: JET-679
title: Things in the background change look between shots: a blue Indian train became a silver western one
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-31T13:54:07+05:30
updated: 2026-12-31T13:54:31+05:30
decisions: 
---

## Request

Keep vehicles, buildings and other background things looking as they do in the shot's opening picture, in the filming words, in retakes and in the clip check.

## Understanding

Three faults in a row. (1) The place says 'dark blue and silver steel' train; the shot list shortened it to 'the silver passenger train' and the scene plan to 'the silver train windows', so the words sent to the video model contradict the opening picture. (2) The retake wording is written from the shot's text only, without the picture, so it asked for 'the silver passenger train remaining identical'. (3) The clip check compares people with their pictures and the place with words only, so a silver train passed. The opening-frame score did jump from 3.15 to 34.6 (limit 9), but after a check retake that is only logged. Assumption: this applies to any song and any background thing, so no train-specific wording.

## Plan

1. Scene plan rules: moves and physical name a background thing plainly, without colour, material or make; the picture shows those. 2. When filming from a still, send the scene plan's words and add one line: everything in the opening frame keeps its look for the whole shot. 3. Retake wording: give the rewriter the opening still and tell it the still wins over the text. 4. Clip check: send the opening still and ask whether the main background things are the same ones; a no is worth a retake. 5. After a retake, if it no longer opens on its still and the first take did, compare both with the still before keeping it. 6. Free tests, then refilm this shot on Omni a few times and check for false alarms on saved good clips. Google credits only.

## Reason

Film mvr_1798703787191_f876b4bf: all stills and place pictures show the same blue Indian train. Shot 2's first take turned it silver halfway; the check caught that, and the retake was silver from its first frame, yet passed and was kept.

## Related files

src/pipeline/planning/scenePlanV1.ts, src/pipeline/prompts/clipPromptsV1.ts, src/pipeline/qa/clipCheckV1.ts, src/pipeline/qa/frameGateV1.ts, src/pipeline/qa/qaRegistryV1.ts, src/pipeline/qa/verifyV1.ts

## Acceptance criteria

Shot 2 filmed again keeps the blue train in each of 3 takes. The kept silver take fails the check. Saved good clips do not start failing.

## Test steps

—

## Thread
2026-12-31T13:54:07+05:30 aquib N: created ticket, status: - -> open
2026-12-31T13:54:31+05:30 aquib N: status: open -> approved
2026-12-31T14:04:45+05:30 aquib N: Built, not committed. Shot 2 refilmed: old words 2 of 2 silver, new 6 of 6 blue. New check: caught both bad takes, 0 false alarms on 34 clips. Dropped the extra prompt line (no effect) and the second comparison after a retake (the check covers it).
2026-12-31T14:06:10+05:30 aquib N: Committed as 3c516cd, not pushed.
