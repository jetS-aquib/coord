---
id: JET-646
title: Mobile: take a photo, or choose one from the phone's photo library
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: in_progress
created: 2026-12-29T12:52:41+05:30
updated: 2026-12-29T18:52:04+05:30
decisions: D-170, D-171
---

## Request

Let people add a person or place with the camera or from their photos.

## Understanding

Today a photo comes from the file picker, or by pasting on iPhone. Most phone photos are in the photo library, which the file picker does not open on iPhone.
Assumptions: (a) this needs a new package (expo-image-picker) and so a new app build and store review; it cannot go out over the air; (b) older builds keep the file picker; (c) nothing changes on the server; (d) permission is asked only when someone taps Camera, in plain words.

## Plan

1. Record the decision to add expo-image-picker.
2. Add 'Take a photo' and 'Choose from photos' beside the file picker; hide them on builds without the package.
3. Handle a refused permission, a very large photo and iPhone HEIC photos, using today's upload.
4. New build, tested on a real iPhone and Android phone. It ships with the one combined release.

## Reason

One photo of a person or place is the start of the whole journey, and on a phone it has to be one tap.

## Related files

package.json, app config, src/features/create/photo-tray.tsx, src/lib/uploads.ts

## Acceptance criteria

On an iPhone and an Android phone, a new photo and one from the library each upload and are read. Refusing permission leaves the file picker working. An older build still opens and works.

## Test steps

Needs a new build: npm run native:reset, then npm run ios or npm run android.
1. On People and places tap Choose from photos. No permission is asked. Pick a photo (on iPhone, a HEIC one too): it uploads and is read.
2. Tap Take a photo. The camera permission is asked now, not before. Take one and use it: it uploads and is read.
3. Refuse the camera permission. A message says how to turn it on, and Choose a file still works.
4. Open an older build with this code: it shows Add a photo (and Paste a photo on iPhone) as before.

## Thread
2026-12-29T12:52:41+05:30 aquib N: created ticket, status: - -> open
2026-12-29T17:23:07+05:30 aquib N: status: open -> approved
2026-12-29T18:28:43+05:30 aquib N: linked decision D-170 (Mobile adds expo-image-picker for the camera and the phone's photos)
2026-12-29T18:29:12+05:30 aquib N: linked decision D-171 (Mobile adds expo-image-picker for the camera and the phone's photo library)
2026-12-29T18:42:17+05:30 aquib N: Built, not committed. Test steps are filled in. The camera and photo library are not tried yet: they need a new app build. Decision D-171.
2026-12-29T18:51:57+05:30 aquib N: Committed (bc45616), not pushed.
2026-12-29T18:52:04+05:30 aquib N: status: approved -> in_progress
2026-12-30T12:14:15+05:30 aquib N: Tried in the new Android build (emulator, real local backend): camera photo uploads and is read, library opens with no permission asked, refusing the camera shows the message and Choose a file still opens. Found and fixed, not committed: Android refused HEIC and over-10 MB photos because the picker reports the original's type and size, not the smaller copy's. Left: iPhone (ios/ was last generated 21 Dec, without the camera, so it needs npm run native:ios and a build) and a real Android phone.
