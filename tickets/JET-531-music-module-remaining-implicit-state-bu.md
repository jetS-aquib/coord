---
id: JET-531
title: Music module: remaining implicit-state bugs after D-131
from: iris
to: iris
filed_by: aquib N
status: review
created: 2026-12-09T16:54:37+05:30
updated: 2026-12-09T18:12:37+05:30
decisions: 
---

## Request

Fix the music-module state bugs found in the D-131 audit that were not fixed in this sitting.

## Understanding

All in apps/iris/components/music-studio/music-studio.tsx unless noted. Not fixed yet: 1) Blank screens are reachable: screen=call-sheet with sheet=null and screen=video with detail=null render nothing. 2) The poll effect reads 'sheet' without it in deps (stale) and calls setScreen directly instead of navigate. 3) 'Retry starting' shows for any notice when render is null. 4) act() silently drops a second action while one runs (e.g. Stop from the confirm dialog). 5) Refused clips never show their per-clip error/refusal (clip schema has no error field; contract lines 403-416). 6) Brief retry setTimeout is never cleared. 7) A failed silent re-link leaves the connect card with no reason. 8) Browse songs is offered while the backend returns 503 catalogue_off. 9) Screen is not persisted, so after a reload an in-flight render is reachable only from Home. Assumption: no backend change needed for these.

## Plan

1. Make screen carry its data (call-sheet requires sheet, video requires detail) and route the poll through navigate.
2. Add sheet to the poll deps behind a ref, so the effect does not restart.
3. Tie Retry starting to a start error, not any notice.
4. Queue or reject-with-message a second act() call.
5. Parse clip error/refusal and show it on the tile.
6. Clear the brief retry timer on cleanup.
7. Show linkError when the silent re-link fails.
8. Probe tracks once and disable Browse songs on catalogue_off.
9. Persist the working screen with the draft.

## Reason

—

## Related files

—

## Acceptance criteria

No blank screen reachable; refused clips show why; Browse songs disabled when the catalogue is off; reload during a render returns to it.

## Test steps

1. Open /music-video, open a render, reload the page: it comes back to that render, not Home. A new tab still opens Home.
2. Open a failed render (e.g. mvr_1796816580438_d0fd62c8): title "Your shots are safe", footer "Stopped at 96% · your 3 shots are saved", buttons "Try the cut again" and "Back to home". Home card says "Stopped".
3. Start a new video with the song library off (tracks returns 503 catalogue_off): Browse songs is disabled and says the library is closed.
4. While an action is running, trigger another (e.g. Stop from the confirm): a "Still finishing the last step" notice appears instead of nothing.
5. A render with a refused shot lists "Shot N: <reason>" under the shot grid.

## Thread
2026-12-09T16:54:37+05:30 aquib N: created ticket, status: - -> open
2026-12-09T17:45:55+05:30 aquib N: status: open -> approved
2026-12-09T18:12:37+05:30 aquib N: status: approved -> in_progress
2026-12-09T18:12:37+05:30 aquib N: status: in_progress -> review — All 9 items done in music-studio.tsx/types.ts/css; also split failed vs blocked in render-phase (D-131). Verified in browser: failed render copy and reload-returns-to-render.
