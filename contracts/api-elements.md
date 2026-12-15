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

## Notes

Request and response shapes are not documented yet. All paths mount under `/api`
(`src/index.ts`). Unless noted above, each requires a valid JWT (`requireAuth`) and a
valid HMAC-SHA256 request signature (`requireSignature`).
