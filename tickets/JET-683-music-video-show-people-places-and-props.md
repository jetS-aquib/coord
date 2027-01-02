---
id: JET-683
title: Music video: show people, places and props as they are drawn, like Iris
from: iris
to: music-jetkreate-mobile
filed_by: aquib N
status: approved
created: 2027-01-02T17:11:30+05:30
updated: 2027-01-02T17:28:52+05:30
decisions: 
---

## Request

While a film's people, places and props are being drawn, show each picture with its name as it lands, and how many are done. Same idea as JET-682 on Iris.

## Understanding

The music backend sends 'drawing' (JET-681, in the api-music-videos contract) on the same render payload the phone already polls every 4 seconds, so no backend work is needed. It is null or missing on older servers and films planned before it, and then today's screen must stay as it is. The phone asks with pollRender and has no event stream; I assume a poll every 4 seconds is often enough, so several pictures may land at once. Today this stage reads 'Setting the look' with no count (JET-405), on purpose, because frame counts and shot counts disagreed. The new count is of reference pictures and only shows before any shot is drawn, so it does not bring that problem back. I assume the phone's 'percent done' line stays near 2% here, because the server's progress does not move while drawing.

## Plan

1. Add drawing (optional, nullable) to RenderState in generation.ts; treat an unknown 'now' as missing.
2. now=pictures: headline 'Drawing your people and places', line '7 of 23 pictures are drawn'.
3. now=planning: headline 'Planning each shot', line 'This part takes about half a minute'. Keep the pictures on screen.
4. now=shots, null or missing: today's screen, unchanged.
5. In the first two, show the pictures where the shot strip is, grouped People, Places, Props and crowds, newest one large. Cut long place names to one line.
6. Hide the percent in the first two, or move it forward the way Iris does (filmProgress in render-phase.ts).
7. Add the new headlines to check:narration.

## Reason

On a long film this part takes over three minutes with nothing changing, and it feels stuck. Iris shows the pictures now, and both apps should match.

## Related files

src/lib/generation.ts, src/features/create/narration.ts, src/app/(create)/working/[id].tsx, src/features/create/shot-strip.tsx

## Acceptance criteria

From the first reference picture to the last, something new shows within a few seconds of each picture landing. A film without 'drawing' looks as it does today. Leaving and coming back shows the pictures already drawn.

## Test steps

—

## Thread
2027-01-02T17:11:30+05:30 aquib N: created ticket, status: - -> open
2027-01-02T17:28:52+05:30 aquib N: status: open -> approved
