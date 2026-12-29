---
id: JET-635
title: Picture maker: draw an invented person as one matching character set, whole body from several sides
from: iris
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-28T15:54:46+05:30
updated: 2026-12-28T16:05:17+05:30
decisions: D-163
---

## Request

A person made from words should come back as one consistent character: a close face, then the same person full length from the front, side and back, in the same clothes. Each stays its own picture.

## Understanding

Today an invented person gets a portrait plus clothes with nobody inside. pictureMakerV1.ts drawOneV1 passes no reference when it draws 'front' for role face, on purpose ('matched to each other, never to the portrait'), so the clothes do not match the portrait. Seen twice: 'middle-aged Indian man' gave a blue shirt in the portrait and a maroon kurta in the clothes. With the clothes written out (mustard kurta, denim jacket, white sneakers) the portrait's kurta was embroidered and the other was plain, and the back view had lost the back of the kurta.
Tried on the local backend with set made_2fe96f21-cda6-41cc-8752-77644bc07649, using only changes to the face picture: full length first, then side and back each made from the full-length front. Same person, hair and clothes in all of them.
Assumptions: (a) only for people we invent; a real person keeps their own photo and clothes with no head (D-159); (b) separate pictures, not one sheet: a sheet tried here also matched, but each figure is small, a shot can only be sent the whole sheet, and a sheet was used in the film with failed stills in JET-548 (its cause was not proven); (c) not tried in a film: stills and Seedance may read a full-length person in the outfit slot as a second person, or refuse it.

## Plan

1. Views for an invented person: face, front, side, back. A real person: unchanged.
2. Draw the front from the face picture, then side and back from that front. Changing the clothes on the front redraws side and back from it.
3. Skip the no-head check for these views; keep it for a real person and for outfits.
4. In a film: send the face plus the one full-length view that fits the shot, labelled as the same person, not as clothes only.
5. Test one still and one draft clip each way before switching it on. Paid tests need a yes first.
6. Old sets keep working. Update api-elements.md; the price is 4 pictures instead of 3. Then iris and mobile add the names of the new views.

## Reason

The tool was given to people to draw detailed, consistent assets. A face and clothes that disagree give the film two different outfits for one person.

## Related files

src/pipeline/casting/pictureMakerV1.ts, src/pipeline/prompts/makerPromptsV1.ts, src/pipeline/casting/referencesV1.ts, src/pipeline/prompts/castTextV1.ts, src/pipeline/prompts/pictureJobsV1.ts

## Acceptance criteria

From words with no clothes in them, all four pictures show one person in one outfit. A real photo is still never redrawn. In a test film the person appears once per shot, in those clothes. The price shown is the price charged.

## Test steps

Send these signed in, to a local backend. Steps 2 and 3 charge the signed-in account.

1. `GET /api/elements/pictures/price?role=face`: face, front, side, back, and the price of four. With `&ownFace=true`: front and back only.
2. `POST /api/elements/pictures` with `{"role":"face","words":"a middle-aged Indian man"}`, then `GET /api/elements/<id>` until `status` is `review`: four pictures of one man in one outfit.
3. `POST /api/elements/<id>/pictures/front` with `{"instruction":"change the clothes to a navy suit"}`, then `/pictures/side` with `{}`: the side now shows the suit.
4. Approve it, put it on a person of a film at its plan screen (JET-624, step 5) and preview the stills: he appears once in each of his shots, in those clothes.
5. Make a set from your own photo: your photo stays the face, and the other two are clothes with nobody inside.

## Thread
2026-12-28T15:54:46+05:30 aquib N: created ticket, status: - -> open
2026-12-28T15:57:51+05:30 aquib N: status: open -> approved
2026-12-28T16:05:17+05:30 aquib N: linked decision D-163 (Someone made up is drawn whole, as one matching set)
2026-12-28T16:06:21+05:30 aquib N: Built, not committed. Three real sets: one person in one outfit in all four pictures. Omni film test: once in each of four stills and two clips, in those clothes. Changing the front does not redraw side and back by itself, because that would charge for pictures nobody was shown a price for; the apps offer it (JET-636, JET-637). Not tried on Seedance yet: waits for the dev's yes, about $0.82.
2026-12-29T12:07:55+05:30 aquib N: Seedance test, 2 clips, $0.82 (dev said yes). Committed as 099a5a1. From behind: the whole-body back picture was accepted, one man, right clothes. Facing the camera: Seedance refused the whole-body front picture (InputImageSensitiveContentDetected.PrivacyInformation, content[1], may contain real person); the pipeline dropped it and filmed from the face picture, the place and the words. The clothes still matched. The body picture goes as a plain link while the face goes as a portrait asset (seedanceRefsV1). The side picture shows a face too and was not tried. Proposed: send front and side body pictures as portrait assets; that needs more than the 4 assets a film may hold now, from the 50 shared with Iris.
2026-12-29T12:20:46+05:30 aquib N: Fixed after the Seedance test, not committed. The front and side body pictures now go through the same registration as faces (bodyAssetUriV1); the back stays a plain link. A film may hold 8 assets, up from 4; faces keep their places, and a body picture with no room is left out. Checked with one clip facing the camera, $0.41: face, body and place all accepted. Clean-up: assets are deleted once every shot is filmed, before the join, and again when a run ends; two registered at the same moment are both remembered; the hourly sweep deletes a stopped film's leftovers at once, not after a day. Library check: 0 of ours before, 2 while filming, 0 after. Side picture not tried on Seedance. Seedance spend on this request: $1.23.
