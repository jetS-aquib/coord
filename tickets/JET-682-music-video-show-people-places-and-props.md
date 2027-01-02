---
id: JET-682
title: Music video: show people, places and props as they are drawn, instead of 0 of 38
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: approved
created: 2026-12-31T14:53:48+05:30
updated: 2027-01-02T17:07:13+05:30
decisions: 
---

## Request

On the Plan step's Drawing your shots screen, use the new drawing field of the film state.

## Understanding

step-working.tsx prints stageCount of stageTotal, which stays 0 until every reference picture is drawn and the shots are planned. The backend now sends drawing (JET-680) on the poll and on the event stream, one event per picture. It is null or missing on older films and servers, so today's text must stay as the fallback. Assumed: the event stream already reaches this screen live.

## Plan

1. Add drawing (optional, nullable) to renderSchema. 2. now=pictures: title 'Drawing your people and places', line '7 of 23 pictures are drawn', and show drawing.pictures as they land with their names. 3. now=planning: 'Planning each shot from these pictures', about half a minute. 4. now=shots: today's screen with stageCount of stageTotal. 5. Let the bar move during the first two; render.progress stays at 1 there. 6. Place names are long sentences: cut to one line.

## Reason

On a 38-shot film the screen stood still for over 3 minutes while about 39 pictures were being drawn, and it felt stuck.

## Related files

apps/iris/components/music-studio/step-working.tsx, apps/iris/lib/music-studio/render-phase.ts

## Acceptance criteria

Something new shows on screen every few seconds from the first reference picture to the last shot picture; a film without drawing looks as it does today.

## Test steps

1. With the music backend on JET-681 (9dfd56a or later), open /music-video, go to Story and press "Make the plan". This uses credits.
2. When drawing starts, the headline is "Drawing your people and places", with "N of M pictures are drawn". Each picture appears with its name under People, Places or Props and crowds, the newest one large, and the bar moves.
3. Then "Planning each shot" for about half a minute, with the pictures still there.
4. Then "Drawing your shots", as before. The bar never goes back.
5. Reload during step 2: the pictures already drawn are still there.
6. On a server without JET-681, the screen looks as it did before.

## Thread
2026-12-31T14:53:48+05:30 aquib N: created ticket, status: - -> open
2026-12-31T14:54:03+05:30 aquib N: Where this says JET-680 it means JET-681. The field is in the contract, next to stageCount.
2027-01-02T17:07:13+05:30 aquib N: status: open -> approved
