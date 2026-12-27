---
id: JET-625
title: Music studio: add pictures and songs from Iris without downloading
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: approved
created: 2026-12-27T21:39:19+05:30
updated: 2026-12-27T21:55:22+05:30
decisions: 
---

## Request

Let people pick an image or song they already have in Iris for a music video, and send one there from Iris with 'Use in music video'.

## Understanding

Iris files are private and served by Iris; the music backend reads only its own storage. Today a person must download and upload again. The Iris server can read the person's own file and store it through the upload link the studio already uses, so I believe no music-backend change is needed.
Assumptions: (a) the item was already paid for when it was made in Iris, so copying is free and nothing is charged twice; (b) the server checks that the person owns the item, from its id, and never takes a web address from the browser; (c) images JPEG, PNG or WebP up to 10 MB and songs MP3 or WAV up to 50 MB, as now; (d) the copy is separate, so deleting the Iris original does not break a film; (e) nothing changes for other users of Kreate, Elements or the library, apart from one new menu item.

## Plan

1. Server route: item id in, ownership checked, file copied to music storage, new address out.
2. 'Add from Iris' beside 'Add photos' and in the song step, using the existing library picker.
3. The copied image is read by elements/read like any photo, so it gets its label. A face still asks for consent.
4. 'Use in music video' on images, songs and Elements opens the studio with the item in place. It never starts a paid step.
5. Clear words when a file is too large or the wrong type.
6. Tests for ownership, type, size and no charge.

## Reason

Iris makes the pictures and songs, but none of it connects to the music studio. Batch 5.

## Related files

apps/iris/components/music-studio/references.tsx, apps/iris/components/music-studio/step-song.tsx, apps/iris/components/music-studio/api.ts, apps/iris/lib/music-studio, apps/iris/app/api/music-studio

## Acceptance criteria

An image and a song made in Kreate are used in a music video with no download and no second charge. Someone else's item id is refused. Kreate and Elements otherwise behave as before.

## Test steps

—

## Thread
2026-12-27T21:39:19+05:30 aquib N: created ticket, status: - -> open
2026-12-27T21:55:22+05:30 aquib N: status: open -> approved
