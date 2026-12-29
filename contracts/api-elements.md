---
owner: music-jetkreate-backend
status: stub
---

# /api/elements

**stub: needs review** — generated during onboarding by reading `src/modules/element/element.routes.ts` and the
mounts in `src/routes/index.ts`. This is a *description*, not a source of truth:
the routes validate with zod schemas that are not yet published as a machine-readable
artifact. Prefer generating one (see contracts/README.md) over growing this file.

## Endpoints

- `POST /api/elements`
- `GET /api/elements`
- `PUT /api/elements/:id`
- `DELETE /api/elements/:id`

- JET-542: `POST /api/elements` takes optional `role: face|wardrobe|place`, `consent: true`
  (required for `face`; stored as `{ by, at }` by the server, never writable by a client)
  and `source: 'upload'`. Upload the image first with `GET /api/ai/gcs-presign`. Elements
  without these fields behave as before.
- JET-542: `POST /api/elements/read` `{ imageUrl, role? }` -> `{ role: 'face'|'wardrobe'|'place'|null,
  sure: boolean, name: string, description: string }`. Reads an uploaded photo BEFORE it is saved:
  what it is (skipped when `role` is sent) and its words (a face: "a man with short hair, a beard
  and glasses"; a place: a name like "terraced mountain river valley" plus one line). `imageUrl`
  must be one of our bucket's uploads (400 `bad_image_url`); an unopenable one is 400
  `unreadable_image`. `role: null` = could not tell, the person picks; `sure: false` = a guess to
  confirm. Send `name` and `description` back on `POST /api/elements` so a render never reads the
  photo again (one without a description is read at render time anyway). About 1-3 s, cheap.
- JET-548: the read also recognises a reference / character sheet (several views, labels, one
  or many people and/or places), even when sent with `role: 'face'`. It then adds `items:
  [{ role, name, description, imageUrl, forFace? }]`, one per thing to save: each person's
  front headshot crop as a `face`, their front full-length crop as a `wardrobe` (`forFace` = that
  person's position among the faces in `items`), each place's picture as a `place`. Crops are new
  uploads in our bucket; one that could not be cut is the sheet's own `imageUrl`. At most 4 faces
  and 4 places. Save one element per item instead of the sheet. Top-level `role/name/description`
  are the first item's, so a client that ignores `items` behaves as before. A camera photo of one
  person has no `items`. A sheet read is a few seconds longer.

- JET-623: `role` may also be `prop` (an object seen in several shots) or `crowd` (its extras), on
  `POST`/`PUT /api/elements` and as the `role` sent to `POST /api/elements/read`. The read never
  answers `prop` or `crowd` by itself: a client asks for them, so older apps see no new value.

- JET-624: clean reference pictures, made from up to 3 photos, from words, or both. A made set is an element with
  `source: 'made'`, `role`, `views: [{ view, url }]` (main one first, also `imageUrl`), `status: drawing|review|live|failed`
  and `made: { words, photos, ownFace, error, past }`. Views by role: `face` face, front, back (JET-635:
  someone made up from words has face, front, side, back, and `made.wholeBody: true`); `wardrobe` front, back;
  `place` wide, reverse, spot, detail; `prop` front, side; `crowd` group. Each view is its own picture.
  - `GET /pictures/price?role=&ownFace=true&view=` -> `{ role, views, creditsEach, credits }`. `ownFace=true` when a
    person's photo is sent; `view` for the price of one change.
  - `POST /pictures` `{ role, photos?, words?, name?, consent?, credits? }` -> 202 the element, `drawing`. Photos must be
    our uploads. A `face` with photos needs `consent: true` (400 `consent_required`); their photo stays the face and is
    never redrawn (the rest: JET-642 below). A `face` from words alone is someone made up and needs no consent. Send `credits` = the price
    shown: 409 `price_changed` (`details.credits`) if it went up. 402 `insufficient_credits`.
  - `GET /:id` -> the element. Poll every 2-3 s while `drawing`; views appear as they land (about 15-45 s a set).
    `made.error` says in words what could not be made; those pictures are not charged.
  - `POST /:id/pictures/:view` `{ instruction?, credits? }` -> 202. Changes that one picture; no instruction draws it
    again (also how to make a missing one). 400 `real_face` for a person's own photo, 409 `still_drawing`. Changing the
    main view leaves the others as they were: offer to draw those again, they then follow the new one.
  - JET-635: with `made.wholeBody`, front, side and back show the same person whole, in the clothes of the face picture.
    The front is drawn from the face, side and back from the front: after a change to the front offer side and back
    again, after a change to the face offer the front first. A set without it (made before) has
    clothes with nobody inside, as above. Show a view you do not know under its own name.
  - JET-642: a real person's set is now whole too: `made.wholeBody: true`, views face (their own photo), front, side,
    back, so `ownFace=true` prices three pictures, not two. Front and side are checked against their photo; one that
    is not them is left out, named in `made.error` and not charged. The back, and clothes outside the photo, are our
    guess: say so on the screen. Sets made before are unchanged.
  - `POST /:id/pictures/:view/undo` -> the element with the picture before; again = forward. Free.
  - `POST /:id/approve` -> `live`. Any change or undo goes back to `review`. A render refuses a set that is not `live` (400).
  - Use it like any element: `references: [{ elementId, role }]` when a film starts, or on one item of a film at its plan
    screen (api-music-videos, `items/:itemId/picture`). Deleting a set a film was made with leaves the film's pictures. A `face` set also dresses that person unless an outfit is sent.
  - `GET /api/elements` lists made sets once `live`, so older apps see nothing new; `?made=all` lists the rest too.
    `PUT` cannot change `source`, `status`, `views`, `made` or `consent`.

## Notes

Request and response shapes are not documented yet. All paths mount under `/api`
(`src/index.ts`). Unless noted above, each requires a valid JWT (`requireAuth`) and a
valid HMAC-SHA256 request signature (`requireSignature`).
