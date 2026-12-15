---
id: JET-546
title: Music: the person's own face photo is cast but never used — make it the lead, in most shots, and keep their clothes
from: iris
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-15T18:50:30+05:30
updated: 2026-12-15T18:51:02+05:30
decisions: 
---

## Request

Render mvr_1797339797036_bc902253 (mv_1797339797036_nj6e5w, song 'Heroine'): one face photo (a man with a beard and glasses) + one place photo. The cast came back @image1 = the photo plus four invented people (Rohan, Pooja, Vikram, Neha). @image1 is in 0 of 34 shots (castTags count: @image1 0, @image2 16, @image3 22, @image4 8, @image5 6). The logline is about 'a confident woman'. The person sees a different man in frames and calls it face drift. Also the photo's clothes are dropped: the face read says 'not their clothes' and the treatment's wardrobe invents an outfit.

## Understanding

withFaceReferencesV1 sets castFromPhotos and puts the photo first, but nothing tells the treatment or shot list that @image1 is the lead: the cast lines are equal (treatmentV1 ~L213) and the writer follows the song's title instead. Assumptions: a face photo means 'I am in this video, as the lead' (JET-545 tray copy says exactly that: 'Your photo is the lead; the director casts everyone else'); with 2+ face photos all are leads; the place part already works (all sections were set in the mountain terraces). Stills already use photoUrl for the people in a shot (shotPhotosV1), so once @image1 is in shots the likeness should hold; the redrawn call-sheet portrait is fine because iris shows the photo beside it.

## Plan

1. treatmentV1: mark photo faces in the cast lines ('@image1 — THE LEAD: the artist, playing themselves; the story is about them') and say the logline is about them.
2. shot list: after planning, if a photo face is in fewer than ~half of the people shots, add them to the narrative/performance rows (a guard, as withSuppliedPlacesV1 does for places).
3. Cast-around: the invented people are support (castAroundV1 prompt says so); don't invent a second lead of the song's title gender.
4. Wardrobe: with a face photo and no outfit photo, the lead's default wardrobe is what they wear in the photo (read it as a wardrobe once, or let the treatment's wardrobe line say 'as in their own photo') — or tell us to ask for an outfit photo instead; your call, say which.
5. Test: one face photo on a female-titled song → @image1 in most rows, logline names them.

## Reason

The person uploaded their own face to be in the video and got a video without them.

## Related files

src/services/render/treatmentV1.ts, src/services/render/referencesV1.ts, src/services/render/renderOrchestratorV1.ts, shot list

## Acceptance criteria

A render with one face photo: the call sheet logline is about that person, @image1 is in at least half the shots with people, frames show their face; with no outfit photo they wear what they wear in their photo (or the decision says otherwise).

## Test steps

—

## Thread
2026-12-15T18:50:30+05:30 aquib N: created ticket, status: - -> open
2026-12-15T18:51:02+05:30 aquib N: status: open -> approved
2026-12-15T18:56:06+05:30 aquib N: Built (uncommitted). (1) Photo faces are marked lead:true; the treatment and shot-list writers read them as 'THE LEAD: the artist, playing themselves… whatever the title suggests' (writerCastLinesV1). (2) Guard withLeadsInShotsV1: if leads are in under half the shots with people, the support member used most gives up shots to them (tag swapped in action + cast). (3) Clothes: a face with no outfit photo gets its outfit read once (readOutfitV1, worded flash call) and it is fixedWardrobe: the bible keeps it, no act change. Decision on item 4: keep the photo's clothes, no extra ask. (4) castAroundV1 says the others are support, not a second lead. Plan cast schema gains lead/fixedWardrobe (optional). Live re-direction of mv_1797339797036 (text calls only): logline now about the lead, @image1 in 22/34 shots (was 0), wardrobe 'a black and white striped polo shirt', no act change. Test steps: render one face photo (no outfit photo) on 'Heroine' -> call sheet logline names the lead; >= half the shots with people list them; their outfit row is what they wear in the photo; frames show their face. No photo = unchanged (cast lines identical, guard no-op).
2026-12-15T19:13:17+05:30 aquib N: Verified from iris on mvr_1797341569218_87d55d17: the photo face is in 9 of 15 people shots (the made-up co-star is in 8), his likeness and striped polo hold in the stills and the final film, and the place photo is the backdrop. Leftovers: the logline still centres the made-up muse; the office lanyard/ID badge from the selfie is carried into shots (filed as JET-547).
