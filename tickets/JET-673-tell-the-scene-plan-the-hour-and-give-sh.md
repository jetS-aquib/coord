---
id: JET-673
title: Tell the scene plan the hour, and give shots filmed from pictures their size, light and opening position
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-31T02:20:52+05:30
updated: 2026-12-31T02:21:09+05:30
decisions: 
---

## Request

Use the pictures and the plan we already make in full: the planner knows the hour, and a Seedance shot filmed from pictures is told its shot size, light and where people stand.

## Understanding

planPlaceV1 gets the place without its hour, so it wrote 08:00 AM for a midnight scene (mvr_1798660498951_47cc48ae); 36 of 879 planned shots clash. The still gets size, light and position; a clip filmed from pictures, with no still, gets none of them. Shots that open on a still keep their prompt word for word. Omni is unchanged apart from the hour in its stills.

## Plan

1. Put each shot's hour in the planner's request, with a rule to keep it. 2. Add shot size, light and opening position to the Seedance prompt with no first frame. 3. New prompt part versions and tests. 4. Rebuild the saved films' prompts and read them; one paid Seedance film.

## Reason

Daylight in shot 1 and night after it in the last film, and framing left to chance.

## Related files

src/pipeline/planning/scenePlanV1.ts, src/pipeline/prompts/promptBuildersV1.ts, src/pipeline/generation/clipsV1.ts, src/pipeline/direction/skillsV1.ts

## Acceptance criteria

No planned shot contradicts its scene's hour on the test songs. Every Seedance shot without a first frame names its size, and its light and position when planned. Prompts of shots with a first frame are unchanged.

## Test steps

—

## Thread
2026-12-31T02:20:52+05:30 aquib N: created ticket, status: - -> open
2026-12-31T02:21:09+05:30 aquib N: status: open -> approved
