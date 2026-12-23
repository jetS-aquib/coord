---
id: JET-595
title: Music studio: say 'Checking your shots' once every shot is filmed
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: review
created: 2026-12-22T19:52:02+05:30
updated: 2026-12-22T19:54:31+05:30
decisions: 
---

## Request

When the render's stage is 'checking', the headline and the director line should say the shots are being checked, not 'Filming · 9 of 9'.

## Understanding

The backend already sends stage 'checking' once the last shot is filmed. render-phase.ts groups it with 'filming', so the title stays 'Filming · N of N' and the line 'is filming' for the whole check, normally up to a minute or two. The step rail should stay on Film, and pause/stop stay as they are. Read from the code in the iris repo, plus the user's report that the screen looked stuck; not watched live. Separately, the backend now keeps each shot's state on 'checking' until all its checks finish, so the quality panel needs no change: it already shows that state.

## Plan

1. In renderPhase, give stage 'checking' its own title ('Checking your shots') and verb ('is checking every shot'); leave the step at Film. 2. Add a test for it in the render-phase tests. 3. Check that the quality panel shows 'Checking' while shots have state 'checking'.

## Reason

On prod render mvr_1797948203213_d78fdac0 (22 Dec 2026) the check ran 3.5 minutes after the last shot and the screen looked frozen on 'Filming · 9 of 9'.

## Related files

apps/iris/lib/music-studio/render-phase.ts

## Acceptance criteria

After the last shot is filmed and until the cut starts, the headline says the shots are being checked. While shots are still being filmed it still says 'Filming · x of y'.

## Test steps

1. Open /music-video and start a video (a 10 second Draft is enough), or open one that is filming.
2. While shots are being filmed, the headline says "Filming · x of y".
3. When the last shot is in, the headline changes to "Checking your shots" and the line under it says the director "is checking every shot". The step rail stays on Film; Pause and Stop still work.
4. The quality check panel counts the shots still being checked under "Checking".
5. When the cut starts, the headline changes to "Cutting it to the music".

## Thread
2026-12-22T19:52:02+05:30 aquib N: created ticket, status: - -> open
2026-12-22T19:52:54+05:30 aquib N: status: open -> approved
2026-12-22T19:54:30+05:30 aquib N: status: approved -> in_progress
2026-12-22T19:54:31+05:30 aquib N: status: in_progress -> review — Headline and director line now say the shots are being checked. Not watched on a live render yet.
2026-12-23T12:13:19+05:30 aquib N: Watched on prod 2026-12-23 (10 s Draft, 2 shots, mvr_1798007956546_1477fd43): Filming 0 of 2, 1 of 2, then 'Checking your shots' / 'Neel is checking every shot' with the rail on Film and Pause and Stop showing, about 8 s, then 'Cutting it to the music'. The panel counted 1 passed, 1 checking.
