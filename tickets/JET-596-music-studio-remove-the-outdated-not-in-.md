---
id: JET-596
title: Music studio: remove the outdated 'Not in the estimate' line from the call sheet
from: iris
to: iris
filed_by: aquib N
status: review
created: 2026-12-23T12:19:28+05:30
updated: 2026-12-23T12:21:50+05:30
decisions: 
---

## Request

Remove the caption 'Not in the estimate: planning calls, continuity checks, song read, transcription, seams and the stitch.' from the web call sheet. STRICT: this must be backward compatible and must not break any existing mobile build, including the one in store review and those on TestFlight. No change to any music backend response: no field removed, renamed, retyped or emptied, cost.excludes included. No app update may be needed. If the work turns out to need a backend or mobile change, stop and ask first.

## Understanding

Since JET-594 the credit quote includes planning, checks, stitch and storyboard, so the line is wrong next to a credit figure. It comes from cost.excludes, which the music backend builds for the US dollar totals (renderCostV1.ts, D-069). For dollars it is still correct, and the admin console shows it there (music-jetkreate-web, renders/[jobId]/page.tsx:82). So the web screen is what should change, not the backend. That is why this is filed at iris and not at the music backend, as first discussed. Checked in code: music-jetkreate-mobile does not read cost.excludes on main or on v1-render-and-design-pass. Not checked: which commit the build in review or the TestFlight builds were made from; with no backend change they cannot be affected.

## Plan

1. Delete the caption at apps/iris/components/music-studio/call-sheet.tsx:173.
2. Remove the then unused required cost field from the call sheet schema (lib/music-studio/types.ts:126), so the web page no longer depends on it. The backend keeps sending it.
3. Type check, music studio tests, and open a real call sheet.
4. Confirm the diff touches apps/iris only.

## Reason

Seen on prod on 2026-12-23 (mvr_1798007956546_1477fd43): the call sheet said planning and checks were not in the estimate, while the quote (about 116) covered the full charge (113).

## Related files

apps/iris/components/music-studio/call-sheet.tsx, apps/iris/lib/music-studio/types.ts

## Acceptance criteria

The web call sheet no longer shows 'Not in the estimate', and its credit figure is unchanged. The diff touches apps/iris only. Music backend responses are unchanged, cost.excludes included, so the mobile build in review and the TestFlight builds behave as before with no update. The admin console still shows its own line.

## Test steps

1. Open /music-video, start a short video with "Preview stills" and wait for the call sheet.
2. Scroll to the end of the shot list: there is no "Not in the estimate" line.
3. The bar at the bottom still says "filming charges up to N credits".
4. Compatibility: the commit touches apps/iris only. No backend or mobile file is changed, and the backend still sends cost.excludes.

## Thread
2026-12-23T12:19:28+05:30 aquib N: created ticket, status: - -> open
2026-12-23T12:20:29+05:30 aquib N: status: open -> approved
2026-12-23T12:21:50+05:30 aquib N: status: approved -> in_progress
2026-12-23T12:21:50+05:30 aquib N: status: in_progress -> review — Removed on the web only. Backend still sends cost.excludes; no backend or mobile file touched.
