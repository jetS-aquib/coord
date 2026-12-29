---
id: JET-650
title: Refilm a clip that shows the reference photo itself
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-29T14:35:14+05:30
updated: 2026-12-29T15:05:49+05:30
decisions: 
---

## Request

Catch a clip that opens on, or cuts to, the person's reference photo, and film it again.

## Understanding

Google gives no way to say what a picture is for, and the prompt already says never to show the photos. A tight face crop did not stop it. This is the one new check in the plan; no checks for odd objects. Not known yet: whether today's clip check already catches it.

## Plan

1. Run today's clip check on the two saved clips that show it.
2. If missed: compare the clip's first frames with the still it was given, and any sudden cut inside it with the photo. Frames come from the video service, no ffmpeg here.
3. Refilm once, logged as our redo and free. If it happens again, film without the face photo.
4. Tests, then all 60 saved test clips: it must flag the known ones and none of the good ones.

## Reason

Omni showed the photo in 1 of 24 clips with real people and 1 of 18 in the six-shot test. It is a person's private photo inside their film, and any viewer would notice.

## Related files

src/pipeline/qa/clipQaV1.ts, src/pipeline/generation/clipsV1.ts

## Acceptance criteria

Both known clips are caught, and no good clip is refilmed.

## Test steps

—

## Thread
2026-12-29T14:35:14+05:30 aquib N: created ticket, status: - -> open
2026-12-29T15:05:49+05:30 aquib N: status: open -> approved
2026-12-29T15:10:02+05:30 aquib N: The dev marked the clip that opens on the portrait (c20) as a bad mistake.
