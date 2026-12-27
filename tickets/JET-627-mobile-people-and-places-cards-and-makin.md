---
id: JET-627
title: Mobile: people and places cards, and making clean pictures from a photo or words
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: in_progress
created: 2026-12-27T21:39:23+05:30
updated: 2026-12-28T01:39:07+05:30
decisions: 
---

## Request

The same cards and picture maker as web, on the phone.

## Understanding

Web and mobile should offer the same things. The picture maker lives in the music backend, so the phone calls the same routes as web. 'Add from Iris' is web only for now, because the app has no Iris library. JET-612 (own photos) comes first and this builds on its component.
Assumptions: (a) waits for the backend routes in api-elements.md; (b) the build in App Review needs none of this; (c) when the server does not offer the routes, the screen is hidden and the app works as today; (d) JavaScript only, so it can go out over the air to builds with the same fingerprint.

## Plan

1. Cards for people, outfits, places, props and crowds, as on web.
2. Tap a card for a full-height sheet: Camera or library, Describe, then Use these, Change something, Try again.
3. Price before anything paid, and progress that survives leaving the screen.
4. A real face keeps the person's own photo; consent once per face.
5. Same words as web.

## Reason

A change to the journey is finished when web and mobile both have it. Batch 5.

## Related files

src/features/create, src/app/(create)/plan.tsx, src/lib/generation.ts, src/lib/uploads.ts

## Acceptance criteria

On a phone, one rough photo and one description each become approved cards that the film uses. A server without the routes shows no new screen, and requests are the same as today.

## Test steps

—

## Thread
2026-12-27T21:39:23+05:30 aquib N: created ticket, status: - -> open
2026-12-27T21:55:28+05:30 aquib N: status: open -> approved
2026-12-28T01:39:07+05:30 aquib N: status: approved -> in_progress
