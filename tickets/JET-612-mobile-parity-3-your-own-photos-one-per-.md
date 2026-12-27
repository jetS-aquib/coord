---
id: JET-612
title: Mobile parity 3: your own photos: one per person, outfit and place
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: review
created: 2026-12-26T15:33:15+05:30
updated: 2026-12-28T01:39:07+05:30
decisions: 
---

## Request

Let people put themselves, their clothes and their places in the film from the phone.

## Understanding

Web sends references[] on create-and-render after reading each photo with POST /api/elements/read; mobile has none of this. The routes exist and answer 403 references_off when not offered, in which case the section stays hidden. This becomes the People step of the new journey, so build it as its own component, first placed in Direction. Consent to use a face must be asked, as web does. Seedance cannot film some real faces, so model choice and photos must agree before filming starts, not after. Rules: the backend stays additive, the build in App Review needs none of this, and no backend change is required. Works against today's server. JS only, so it can go out over the air to builds with the same fingerprint. Code: simple, small files, short comments.

## Plan

1. Add from library or camera; upload with the signed link the app already uses.
2. The server says what each photo is; one tap corrects it.
3. Name a face; outfits stay with their person.
4. Ask for consent once per face.
5. Send references; mark 'Your photo' on the call sheet cast.
6. Hide everything on references_off.

## Reason

Web and mobile should offer the same things (dev, 2026-12-26). Found by comparing the code of both apps and walking the app in the emulator. This is the largest gap: the app cannot star the user.

## Related files

src/lib/generation.ts, src/lib/uploads.ts, src/app/(create)/brief.tsx, src/app/(create)/plan.tsx, src/features/create

## Acceptance criteria

A film made on the phone with one face, one outfit and one place shows all three on the call sheet. Without photos the request is the same as today. A server that refuses references shows no photo section.

## Test steps

Steps 1 to 3 use a little AI for reading photos; step 4 spends credits on stills.

1. Pick a track, open Direction and tap Add photos. Add a face, an outfit and a place. Each should say what it is.
2. Tap the face and change the name. The sheet should stay above the keyboard.
3. Tap Continue without agreeing to use the face. A red line should ask you to confirm. Turn the switch on.
4. Tap Continue, then Preview stills. The call sheet should show "Your photo", "Your outfit" and "Your place".
5. Start another film without photos. It should work as it did before.

Photos come from the system file picker, or Paste a photo on iPhone. Camera and the iPhone photo library need a new build.
Checked on the Android emulator against a stub. Not checked: iPhone, light theme, the real server.

## Thread
2026-12-26T15:33:15+05:30 aquib N: created ticket, status: - -> open
2026-12-27T21:55:18+05:30 aquib N: status: open -> approved
2026-12-28T00:57:23+05:30 aquib N: status: approved -> in_progress
2026-12-28T01:39:07+05:30 aquib N: status: in_progress -> review
