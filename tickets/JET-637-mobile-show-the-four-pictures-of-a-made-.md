---
id: JET-637
title: Mobile: show the four pictures of a made-up person (face, front, side, back)
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: approved
created: 2026-12-28T16:05:23+05:30
updated: 2026-12-28T18:16:30+05:30
decisions: 
---

## Request

Name the new pictures of a person made from words, and offer the right ones again after a change.

## Understanding

JET-635 gives someone made up four pictures: face, front, side, back, with made.wholeBody true. The body pictures show the person, not empty clothes. Today the app has no name for 'side' and calls the others 'Clothes'. Assumptions: a real person and older sets keep today's names; no new route; prices already come from the server.

## Plan

1. With made.wholeBody: Face, Front, Side, Back. Without it: as today. 2. After a change to the face offer front, then side and back; after a change to the front offer side and back, with the price. 3. Show a view the app does not know instead of hiding it. 4. Tests for both kinds of set.

## Reason

Without it the side picture is paid for but not shown, and the body pictures are labelled as clothes.

## Related files

src/features/create/pictures.ts

## Acceptance criteria

A person made from words shows four named pictures. After the front changes, side and back are offered with their price. A real person looks as before.

## Test steps

—

## Thread
2026-12-28T16:05:23+05:30 aquib N: created ticket, status: - -> open
2026-12-28T18:16:30+05:30 aquib N: status: open -> approved
