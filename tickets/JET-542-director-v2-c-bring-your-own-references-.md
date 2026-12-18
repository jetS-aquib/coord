---
id: JET-542
title: Director v2 C: bring your own references - upload face, wardrobe, place photos and film from them
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-15T13:21:26+05:30
updated: 2026-12-15T17:27:19+05:30
decisions: D-134, D-135
---

## Request

Let users (the pitch client) upload character and background reference images and have frames drawn from them.

## Understanding

Strictly additive. Upload reuses /api/ai/gcs-presign with image/jpeg|png|webp, 10MB cap. References are Elements with new optional role (face|wardrobe|place|prop|style), consent {by, at} and source:'upload'; existing Elements unchanged. Projects and create-and-render take optional references[] {elementId, role, castTag?, placeTag?}; absent = today. One availability flag (referencesUpload) because this is a user-facing feature. Faces become the cast portrait drawn from the photo (Nano Banana identity edit) and locked; places become location plates; clips with no pinned start use Omni reference_to_video (max 2 people x 3 refs). Google blocks recognisable people even with consent: we surface a friendly refusal, never retry. Uploads are deletable and go with the project. OPEN: whether the pitch client's artist is a public figure (may need a Vertex allowlist).

## Plan

1. Presign accepts image types; Element schema optional fields.
2. references[] on MusicVideo + create-and-render validation (ownership, max counts per role).
3. Cast resolution: face refs -> portrait from photo, locked; wardrobe refs into the identity line.
4. Location plates from place refs.
5. omniVideoService: reference_to_video mode when references exist and the start is not pinned.
6. Refusal mapping (celebrity/minor) to a plain message on the shot and on the reference.
7. Contract + tests (no references = identical request shape).

## Reason

Element {character|background|object, imageUrl} exists but only selectedCharacters[].imageUrl reaches renders; backgrounds are ignored; no image upload (URLs only); Omni gets first/last frame only, its reference mode (up to 6 images, 2 people x 3) is unused.

## Related files

src/modules/element/*, src/models/Element.ts, src/models/MusicVideo.ts, src/modules/musicVideo/*, src/services/ai/omniVideoService.ts, src/services/ai/thumbnails.ts, src/services/render/renderOrchestratorV1.ts, contract music-videos/elements

## Acceptance criteria

Upload 2 faces + 1 place, render: call sheet portraits match the photos, stills keep those faces, the place matches; a render without references sends exactly today's request.

## Test steps

—

## Thread
2026-12-15T13:21:26+05:30 aquib N: created ticket, status: - -> open
2026-12-15T13:22:00+05:30 aquib N: linked decision D-134 (Feature flags only gate user-facing availability; quality and prompt fixes ship directly)
2026-12-15T13:22:00+05:30 aquib N: linked decision D-135 (Director v2 stays on /api/v1: references are Elements, co-directing lives inside the review state)
2026-12-15T17:27:19+05:30 aquib N: status: open -> approved
2026-12-15T17:42:25+05:30 aquib N: Built, uncommitted. Element gains optional role/consent/source (face needs consent:true). references[] on /:id/render, create-and-render and the project; resolved once at start (ownership, consent, max 4 per role) and copied to the plan. Faces become the cast (locked) via the selected-characters path; outfit photos go with that face and into the line; place photos are told to the treatment and used as that place's plate, no drawing. Kinder message when an uploaded face is refused (same refusalCause). Availability flag render.referencesUpload. Not done: Omni reference mode (needs a paid probe of its API), presign type/size limits (it is shared with other uploads; tightening would break them).
2026-12-15T18:16:15+05:30 aquib N: Fix from first real test (mv_1797337798960): a face sent as 'Face 1' with no description was cast with no gender, so the treatment dressed a man in a lehenga; 'Place 2' matched no location so its photo was never the plate. Now each reference with no description is read from its photo once at casting (render.takePick, describeReferenceV1): faces get 'a man/woman…, age, build, hair' (no clothes), places a name + one line; and a brought place the writer skipped takes over the most-used location. Fails soft. The render's own failure was the dev server reloading on half-edited JET-541 code mid-run, not this.
2026-12-15T18:20:30+05:30 aquib N: Face photos are now read by the Decisions API (new step render.faceRead, qa kind, default gemini-decision-1 like the frame/clip checks, D-127): scored man/woman, age, hair, beard, glasses; unsure (<0.6) = 'a person'. Falls back to the worded flash read if Decisions is not the reader or fails. Places and outfits stay on the worded read (render.takePick): the director needs words for them, which Decisions cannot give.
2026-12-15T18:26:56+05:30 aquib N: Added: (1) one face photo + a director with a 4-6 range -> the photo is @image1 and the director casts the others around it (castAroundV1, told who is already cast); picked library characters stay exact as before. (2) POST /api/elements/read for the upload screen (Decisions picks face/place/outfit, then the words); contract api-elements.md. Step renamed render.referenceRead. Iris UI asked for in JET-545.
2026-12-18T13:07:13+05:30 aquib N: Committed in c689f11 (JET-541/542/543), flag referencesUpload on. Left out on purpose: Omni reference mode (needs a paid probe) and tighter presign limits (shared with other uploads). Ready for done.
