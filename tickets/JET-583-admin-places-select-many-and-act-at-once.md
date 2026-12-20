---
id: JET-583
title: Admin Places: select many and act at once (Use it, Stop using, Redraw, Throw away)
from: music-jetkreate-backend
to: music-jetkreate-web
filed_by: aquib N
status: approved
created: 2026-12-21T01:56:38+05:30
updated: 2026-12-21T01:57:17+05:30
decisions: 
---

## Request

On the Places screen (JET-582), let people tick many places, or all on the tab, and press one button for all of them.

## Understanding

Backend done on feat/director-rnd (uncommitted): POST /api/admin/library/places/bulk {action: 'approve'|'retire'|'redraw'|'delete', ids: string[1..200]} -> 200 {action, done, failed, results:[{id, ok, status?, error?, message?}]} in the order sent. Each id is done on its own; one in the wrong state (e.g. approving one already in use -> library_place_wrong_state, or one still drawing -> library_place_drawing) does not stop the rest. Redraw is queued 3 at a time server-side; those places show status drawing, so the screen's existing poll picks them up. Delete also removes the place's inspiration photos. Assumption: 'select all' means all loaded on the current tab and filter, not every place in the database.

## Plan

1. A tick box on every card and a 'Select all (N)' box at the top of each tab; the count of selected shows in a bar that slides up from the bottom.
2. Bar buttons per tab: Needs a look -> Use it, Redraw, Throw away; In use -> Stop using, Redraw. Throw away asks once ('Throw away 12 places? This can't be undone').
3. Send one POST /places/bulk (split into chunks of 200 if more); show 'Done 10, 2 couldn't' with the plain message per failed card, keep the failed ones ticked.
4. Refresh the tab after; redrawn cards show the drawing spinner.
5. Keyboard: shift-click selects a range.

## Reason

77 sheets are waiting in Needs a look; approving or throwing them away one card at a time is slow.

## Related files

apps/admin/app/(console)/tuning/places/page.tsx

## Acceptance criteria

Select all on Needs a look, press Use it: every place moves to In use in one go, and a place that could not move says why on its card. Bulk Throw away asks once and removes the places. Bulk Redraw shows spinners and the new pictures appear without reloading.

## Test steps

—

## Thread
2026-12-21T01:56:38+05:30 aquib N: created ticket, status: - -> open
2026-12-21T01:57:17+05:30 aquib N: status: open -> approved
2026-12-21T01:58:35+05:30 aquib N: Built (uncommitted, on top of 582). Tick box on every card + 'Select all (N)' per tab (loaded cards on the current tab and director filter); shift-click ticks a range. A bar at the bottom shows 'N selected' with Needs a look: Use it / Redraw / Throw away; In use: Stop using / Redraw; Clear. Throw away asks once inline ('Throw away 12 places? This can't be undone.'). Sends POST /library/places/bulk in chunks of 200, then 'Done 10, 2 couldn't'; failed cards stay ticked with a plain reason on the card. Page refreshes after; redrawn cards show the spinner and the 5 s refresh picks up the new pictures. Typecheck + 33 tests green. NOT checked in a browser (Chrome extension not connected), no writes run. TEST STEPS: 1) Places > Needs a look: Select all, Use it: all move to In use; any that couldn't say why on the card and stay ticked. 2) Tick 2, shift-click a later card: everything between is ticked. 3) Throw away: asks once, then they're gone. 4) In use: tick 2, Redraw: they go to Needs a look with spinners and new pictures appear without reloading.
