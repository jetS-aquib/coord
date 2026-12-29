---
id: JET-643
title: Director's pitch and story know the person's own people and places from the start
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-29T12:52:16+05:30
updated: 2026-12-29T14:14:43+05:30
decisions: 
---

## Request

Set the people and places first, then plan everything else from them: pitch, story and shots.

## Understanding

The pitch (POST /api/music-videos/brief) gets the song, title, director, trim and picks, but no photos, so it is written without knowing who or where. The story and shots already use the photos, as a name and a one-line description each.
This lets /brief take the same references the film start takes, so the pitch and its suggested picks are written around these people and places.
Assumptions: (a) optional and additive: a request without references gives today's pitch, so the installed app is unaffected; (b) descriptions are sent, not pictures, since they are already read and saved; (c) a set still being drawn or waiting for approval counts here, because its description is enough for a pitch, while the film itself still needs an approved set; (d) places brought by the person come before places we suggest; (e) it does not rewrite the story writer, which is batch 7.

## Plan

1. Add optional references to /brief, checked to belong to the person asking.
2. Tell the pitch who is in the film and where it happens; it may not replace them.
3. Preselect the matching picks, unless the person already chose.
4. Check that the story and shot writers name every person and place brought, and add tests for it.
5. Compare pitches with and without on three songs, on Google credits. Update api-music-videos.md.

## Reason

A pitch that ignores the uploaded person and place has to be thrown away, or the film drifts from what was promised.

## Related files

src/modules/musicVideo/v1/directorsRoutesV1.ts, src/pipeline/direction/briefV1.ts, src/pipeline/direction/directV1.ts, .coord/contracts/api-music-videos.md

## Acceptance criteria

With one person and one place sent, the pitch and the story are about them on three songs. Without references the request and answer are the same as today. Another person's element is refused.

## Test steps

1. Make a set for one person and one place in the picture maker.
2. Send POST /api/music-videos/brief for a song with those two in `references`. The pitch names that person and that place.
3. Start the film. The story uses them, and also has at least one other place.
4. Send /brief without `references`. It answers as before.

## Thread
2026-12-29T12:52:16+05:30 aquib N: created ticket, status: - -> open
2026-12-29T13:06:45+05:30 aquib N: status: open -> approved
2026-12-29T13:30:52+05:30 aquib N: Built, not committed. Pitch, story and look follow the person and place on 3 of 3 songs. Also found: the scene writer never heard about the places (fixed), and one place brought could become the whole film (now 5 of 6 samples use more than one place). Beyond the plan: small changes to scriptV1.ts and treatmentV1.ts.
2026-12-29T14:14:42+05:30 aquib N: status: approved -> in_progress
2026-12-29T14:14:43+05:30 aquib N: status: in_progress -> review — Committed a68df29, not pushed.
