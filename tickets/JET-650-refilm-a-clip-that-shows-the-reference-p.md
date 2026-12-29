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

Added 29 December, waiting for the dev's yes: also catch a clip that jumps to a different picture partway, and one where something fades in from nothing.

## Understanding

Google gives no way to say what a picture is for, and the prompt already says never to show the photos and to film one continuous shot. A tight face crop did not stop it.

Measured on 29 December, before any code:
- Today's clip check catches none of it. It passed all 8 known bad clips it was given: 1 photo, 6 jumps, 1 fade-in. It also passed the 4 good ones.
- Comparing each frame with the one before (8 a second, no AI) does. On 145 saved Omni clips, 13 have one sudden change at least 2.2 times bigger than anything near it. Every other clip is at 1.4 or less. All 13 were looked at and are real jumps. The photo clip is one of them.
- So about 1 clip in 11 jumps. The dev had marked 7 of the 13: 5 as a mistake, 2 as clean.
- A tree fading in (g2-4) is too gradual for this. Only a question to the AI could catch it, and that is not tried yet.

Assumption for the dev to confirm: every jump is refilmed, including the kind they marked clean, because a number cannot tell those apart.

Not found yet: the second known photo clip. Its film was refilmed since, so it has to be found among older saved clips, or we go with one.

## Plan

1. A frame comparison for jumps, in the clip check. It also covers the photo, which arrives or leaves with a jump. Frames come from the video service, no ffmpeg here.
2. A clip that is the photo from its first frame, with no jump: compare the first frame with the still it was given.
3. Refilm once through the refilm step we already have, within its budget, logged as our redo and free. If the photo shows again, film without the face photo.
4. Things fading in: add one question to the AI call that already watches the whole clip, so no extra call. Keep it only if it catches the known clip 3 times out of 3 and flags none of the clips marked clean. Otherwise leave it out and say so.
5. Tests, then all 145 saved clips again.

## Reason

Omni showed the photo in 1 of 24 clips with real people and 1 of 18 in the six-shot test. It is a person's private photo inside their film, and any viewer would notice.

## Related files

src/pipeline/qa/clipQaV1.ts, src/pipeline/qa/clipCheckV1.ts, src/pipeline/qa/qaRegistryV1.ts, src/pipeline/qa/frameGateV1.ts, src/pipeline/generation/clipsV1.ts

## Acceptance criteria

The known photo clip and all 13 clips that jump are caught. None of the other saved clips is refilmed for a jump. The fade-in question is kept only if it passes step 4.

## Test steps

—

## Thread
2026-12-29T14:35:14+05:30 aquib N: created ticket, status: - -> open
2026-12-29T15:05:49+05:30 aquib N: status: open -> approved
2026-12-29T15:10:02+05:30 aquib N: The dev marked the clip that opens on the portrait (c20) as a bad mistake.
2026-12-29T16:42:10+05:30 aquib N: Request, Understanding, Plan and Acceptance rewritten after step 1 was run: jumps and fade-ins added, with the numbers. The earlier approval covers only the reference photo; the added part waits for the dev's yes.
2026-12-29T16:44:23+05:30 aquib N: The dev said yes to the wider request: refilm every jump, try the fade-in question.
