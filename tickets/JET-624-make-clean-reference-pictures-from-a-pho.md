---
id: JET-624
title: Make clean reference pictures from a photo or from words, for web and mobile
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-27T21:39:17+05:30
updated: 2026-12-27T22:46:59+05:30
decisions: D-159
---

## Request

The user gives a rough photo, or only words, and gets clean pictures of that person, outfit, place, prop or crowd to approve, change or redo before filming.

## Understanding

The dev asked for a side panel where people make or refine references, whether or not they have photos. The maker belongs in this backend so web and mobile share it: mobile talks to us and has no Kreate tools. We already do this for the team's library places: locationSheetV1 draws four views from up to 3 real photos, checks each and lets a person make it live. This opens the same idea to users and adds people, outfits, props and crowds.
Assumptions: (a) each view is its own picture, never one grid: a grid sheet used as a face failed 5 of 7 stills (JET-548); (b) a real person's own photo stays the face picture. We never replace a real face with a drawn one; only body and outfit views are drawn, with the head left out, which also needs no extra place in the shared library of 50 faces; (c) someone we invent gets a drawn face; (d) it is optional: a film without it works as today; (e) it is charged as pictures through the Iris wallet, with the price shown first. A 3-picture set costs us about 14 cents at today's roughly 4.5 cents a picture.

## Plan

1. Views for each kind. Person: face, front, back. Outfit: front, back, no head. Place: today's four. Prop: front and side. Crowd: one group picture.
2. Make from photos, from words, or both. Reuse locationSheetV1's drawing, checks and states.
3. Change one picture from a short instruction, such as 'make it night' or 'remove the logo', keeping the rest. The old picture is kept, so it can be undone.
4. Refuse a face without consent on record. Only pictures in our own storage are read.
5. Routes: price, make, change, approve, progress. Written in api-elements.md before the apps start. Decision record for keeping the maker here.
6. Every call logged with its reason and charged once; a picture we redraw because our check failed is free.
7. Tests first with a made-up picture model, then a small real set on Google credits to look at together.

## Reason

Cleaner pictures going in should mean faces, clothes and places that hold. The pictures-or-prompts test will show how much.

## Related files

src/pipeline/casting/locationSheetV1.ts, src/pipeline/prompts/platePromptsV1.ts, src/modules/element, src/models/Element.ts, src/pipeline/casting/referencesV1.ts

## Acceptance criteria

From one phone photo of an outfit, and from words alone, a user gets clean separate pictures, changes one, approves them, and the film uses them. A real face is never redrawn. The price shown is the price charged. Library places work as before.

## Test steps

No screen uses this yet: send these signed in, to a local backend. Steps 2 and 3 charge the signed-in account.

1. `GET /api/elements/pictures/price?role=wardrobe`: two views and a price.
2. `POST /api/elements/pictures` with `{"role":"wardrobe","words":"a cream sherwani"}`, then `GET /api/elements/<id>` until `status` is `review`: a front and a back of the same outfit, with nobody inside.
3. `POST /api/elements/<id>/pictures/front` with `{"instruction":"make it navy"}`: only the front changes. `/undo` on the same address brings it back.
4. `POST /api/elements/<id>/approve`: `status` is `live`.
5. With a film at its plan screen, copy an outfit's `itemId` from `GET /api/v1/music-videos/render/<jobId>/call-sheet`, then `PUT /api/v1/music-videos/render/<jobId>/items/<itemId>/picture` with `{"elementId":"<id>"}`. Read the call sheet again: that outfit shows your pictures.
6. Preview the stills: that person wears it in every shot they are in.

## Thread
2026-12-27T21:39:17+05:30 aquib N: created ticket, status: - -> open
2026-12-27T21:43:14+05:30 aquib N: status: open -> approved
2026-12-27T21:52:13+05:30 aquib N: linked decision D-159 (The reference picture maker lives in the music backend)
2026-12-27T22:08:34+05:30 aquib N: status: approved -> in_progress
2026-12-27T22:19:51+05:30 aquib N: Maker built, waiting for the commit yes. Mannequins came out with blank heads on the first real run, so clothes are now drawn with nobody inside. Price is per picture delivered; checks, our redraws and failures are free. Not covered yet: putting a made picture on a film already at its plan screen, which 626 and 627 need.
2026-12-27T22:29:10+05:30 aquib N: Maker committed (d8ea635). Last part built, waiting for the commit yes: PUT render/:jobId/items/:itemId/picture puts a made set or an uploaded photo on one person, outfit, place, prop or crowd while the film waits at its plan screen. Both contracts are updated.
2026-12-27T22:46:59+05:30 aquib N: status: in_progress -> review
