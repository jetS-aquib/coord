---
id: JET-622
title: Send outfit and place pictures on own-face and singing shots
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-27T21:33:08+05:30
updated: 2026-12-27T21:58:02+05:30
decisions: 
---

## Request

On Seedance, a shot with someone's own face, or a singing shot, gets only the face pictures. Send the outfit photo and the picture of the place too, and say in words what each person wears.

## Understanding

These shots cannot open on a still (Seedance refuses a real face in a frame, and any frame beside audio), so they are filmed from reference pictures. Today that list is faces only: seedanceRefsV1 asks shotPhotosV1 for facesOnly, and the place picture is never added although every film has one. The prompt also leaves clothes out: once a face is sent, the people lines are dropped, and roleOfV1 keeps only 'the man in his late 20s'. So an uploaded outfit reaches the still and not the film. Seen in local films mvr_1797503488783_c6ceaedf and mvr_1797509899557_8e64e27d, which have an outfit photo and place pictures and were sent neither.
Assumptions:
(a) Not proven: Seedance accepts a place or outfit picture as a plain link beside portrait assets. It refused a raw portrait there (JET-559), so a picture with a person in it may be refused. That is why step 5 exists. The approved pictures-or-prompts test (about 5 dollars) is the first live proof; this request spends nothing.
(b) Outfit and place pictures do not use the shared library of 50 faces.
(c) An outfit picture exists only when the person uploaded one. Everyone else gets their clothes in words, including an outfit change between sections. Drawn outfit sheets belong to the asset-list request.
(d) Shots that open on a still, on Seedance or Omni, are unchanged: the still already shows clothes and place.

## Plan

1. Move the choice of a shot's place picture out of stillsV1.ts into one function that stills and clips both use, with no change to stills (its own commit).
2. One ordered list per Seedance reference shot: faces first, as now, so the singer keeps their image number; then outfits, then the place. At most 9, the API's limit; faces are never cut.
3. Faces still go as portrait assets; outfits and the place go as plain links.
4. Prompt: name each picture's one job with the PICTURE_JOBS_V1 wording, add what each person wears in this section, and point 'keep the same appearance' at face pictures only. New wording version and snapshots.
5. If Seedance refuses the content, ask once more with faces only and the same words. Save on the shot which pictures were sent and which were left out, and why.
6. Tests first, with a made-up Seedance: own face, singing duo, outfit photo, no outfit photo, outfit change, no place picture, more than 9 pictures, and a refusal. Omni and still-opened shots must send exactly what they send today.

## Reason

The most direct fix for clothes and places that drift. First task of batch 5, Right pictures in every shot.

## Related files

src/pipeline/generation/clipsV1.ts, src/pipeline/casting/stillsV1.ts, src/pipeline/prompts/castTextV1.ts, src/pipeline/prompts/promptBuildersV1.ts, src/pipeline/prompts/pictureJobsV1.ts, src/pipeline/direction/skillsV1.ts, src/models/RenderPlanV1.ts

## Acceptance criteria

A Seedance shot with an own face, an uploaded outfit and a known place is sent all three, each with its job in words. A singing shot still names the right singer. A refusal of the extra pictures still gives a filmed shot, with the reason saved. Omni requests and shots that open on a still are identical to before. The installed app's test passes. No paid call is made.

## Test steps

1. Start a short Seedance film with one face photo and one outfit photo (paid; can wait for the combined test).
2. After filming, open the prompt of a shot with that face on the plan screen. It should name the face, the outfit and the place pictures, then say "... wears ...".
3. If Seedance refused the outfit photo, the shot should still be filmed. In the database, clips.pictures.leftOut lists it as "refused", and the place is still under sent.
4. Open a singing duo shot: the right person sings.
5. Without paying: npx vitest run src/pipeline/generation/tests/clipPicturesV1.test.ts passes.

## Thread
2026-12-27T21:33:08+05:30 aquib N: created ticket, status: - -> open
2026-12-27T21:43:10+05:30 aquib N: status: open -> approved
2026-12-27T21:57:43+05:30 aquib N: Changed from plan step 5 with the dev's yes: a refusal now drops the outfits first and keeps the place, then goes to faces only if refused again. Added: pictures outside Seedance's size limits go as a resized copy.
2026-12-27T21:58:02+05:30 aquib N: status: approved -> in_progress
2026-12-27T21:58:02+05:30 aquib N: status: in_progress -> review
