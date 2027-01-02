---
id: JET-681
title: Say what is being drawn before the shots' own pictures, and stop two avoidable waits
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-31T14:53:46+05:30
updated: 2027-01-02T16:35:55+05:30
decisions: 
---

## Request

The Plan screen said 0 of 38 pictures for minutes while people, places and props were drawn. Tell the app about each one, and make that part shorter where it costs no quality.

## Understanding

Counts cover only each shot's first picture. Reference pictures were saved in groups and never mentioned. In film mvr_1798708261526_9c0375e5 a library lookup held the places for 41 s, and one redrawn car picture held up every other place's extra views.

## Plan

1. New field drawing on the film state and live stream: now, done, total, pictures. 2. Existing counts unchanged. 3. Start the library lookup while the shot list is written. 4. Start each place's extra views when that place is ready. 5. Tests and contract.

## Reason

It looks stuck.

## Related files

src/pipeline/casting/drawingV1.ts, filmPicturesV1.ts, filmSetsV1.ts, platesV1.ts, src/pipeline/run/renderStageV1.ts, planViewV1.ts, src/pipeline/direction/directV1.ts

## Acceptance criteria

Pictures appear one by one in the state while stageCount is 0; no app that ignores the field changes.

## Test steps

—

## Thread
2026-12-31T14:53:46+05:30 aquib N: created ticket, status: - -> open
2026-12-31T14:54:03+05:30 aquib N: Built, not committed. On this film the two waits cost about a minute and a half; not timed on a new film yet. A quicker library lookup was tried and dropped: it changed the answer on 2 of 8 films.
2027-01-02T16:35:55+05:30 aquib N: status: open -> approved
2027-01-02T16:38:23+05:30 aquib N: Seen on a real film (mvr_1798885182463_855a8e39, 33 shots): all 33 reference pictures recorded with names and links, count closed at 33 of 33. From shot list to first shot picture: 178 s, was 212 s on the 38-shot film. The reference pictures took 95 s, was 166 s; the library lookup ended before the shot list did, so it no longer holds anything up. Scene planning took 83 s, was 46 s. Different songs, so a guide, not a strict comparison. Still not committed.
2027-01-02T17:08:56+05:30 aquib N: Committed as 9dfd56a, not pushed.
