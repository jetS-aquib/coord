---
id: JET-592
title: Music studio: send the person's own picks to /brief so the director's pitch matches them
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: review
created: 2026-12-22T15:25:20+05:30
updated: 2026-12-22T16:10:50+05:30
decisions: 
---

## Request

When asking for the director's pitch, send the picks the person (or a starter look) chose, as the new optional 'picks' field.

## Understanding

1. POST /brief accepts optional picks { story, cast, place, mood, where } once JET-590 is deployed; older backends ignore it. 2. Only the person's or a starter's choices go in it, never what an earlier director filled in, or a new director could not make their own choices. 3. Assumption: draft.directorPicks (Iris 0b5c3e81) tells the two apart: a pick that differs from it is the person's; with no directorPicks and a 'where' set, all of them are.

## Plan

1. A small helper beside fillPicks returns the picks that are the person's, using the same comparison.
2. loadBrief adds picks to the /brief body when there are any.
3. After a hand-made pick the pitch already on screen stays; the render follows the picks (backend, JET-590).
4. One test next to the fillPicks test.

## Reason

JET-590: starter looks and hand-made picks can still disagree with the pitch, because the backend is never told about them.

## Related files

apps/iris/components/music-studio/use-studio.ts, apps/iris/lib/music-studio/drafts.ts and drafts.test.mts

## Acceptance criteria

Start from a one-person starter look and change director: the new pitch talks about one person in that look's place. A video with no starter and no changed picks sends no picks.

## Test steps

Needs the music backend with JET-590 deployed (or running locally); without it the picks are ignored.

1. New video, choose a starter look with one person, go to Direction. In the browser's network tab, the `brief` request has `picks` with the look's cast and place. Press "Change director" and pick another: the new pitch is about one person in that look's place.
2. New video without a starter look: the first `brief` request has no `picks`.
3. In that video change "who's in it" to "A crowd", then change director twice. Both `brief` requests have `picks: { cast: "crowd" }`, and the crowd stays.

## Thread
2026-12-22T15:25:20+05:30 aquib N: created ticket, status: - -> open
2026-12-22T16:06:58+05:30 aquib N: status: open -> approved
2026-12-22T16:10:50+05:30 aquib N: status: approved -> in_progress
2026-12-22T16:10:50+05:30 aquib N: status: in_progress -> review — Built in iris, not committed. Beyond the plan: /brief ranks the person's pick first, so remembering the new answer as the director's would lose that pick at the next director change; directorPicksAfter keeps it theirs. No picks are sent for 'I'll direct myself'. Checked in the browser with mocked calls; not against the real JET-590 backend.
2026-12-22T16:15:00+05:30 aquib N: Committed 1de117e0. Tested on localhost against the real JET-590 backend: a one-person starter kept one person in the look's flat across Neel, Jassi and Mira; no starter sent no picks; a hand-picked crowd was sent to, and kept by, two directors in a row.
2026-12-22T17:04:33+05:30 aquib N: Tested on prod (app.jetkreate.com), 10s Draft, stills only: one-person 'Silly little life' look, Neel then Jassi. Both pitches and the real call sheet have one person in that flat.
