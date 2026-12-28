---
id: JET-635
title: Picture maker: draw an invented person as one matching character set, whole body from several sides
from: iris
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-28T15:54:46+05:30
updated: 2026-12-28T15:57:51+05:30
decisions: 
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

—

## Thread
2026-12-28T15:54:46+05:30 aquib N: created ticket, status: - -> open
2026-12-28T15:57:51+05:30 aquib N: status: open -> approved
