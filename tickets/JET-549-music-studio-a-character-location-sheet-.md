---
id: JET-549
title: Music studio: a character/location sheet upload becomes one reference per person, outfit and place (use items from elements/read)
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: approved
created: 2026-12-16T15:37:31+05:30
updated: 2026-12-16T15:38:33+05:30
decisions: 
---

## Request

When POST /api/elements/read answers with items (a reference sheet), replace the one dropped image with one reference per item, each with its own imageUrl, role, name, description, and forFace for outfits.

## Understanding

Backend (JET-548, uncommitted) now recognises a character/location sheet in elements/read and returns items: [{ role: face|wardrobe|place, name, description, imageUrl (a crop in our bucket, or the sheet itself if no crop), forFace? }]. forFace uses Iris's existing meaning: index among the faces. Assumptions: a sheet's items count against the same per-role cap of 4 (extra items dropped by the screen, with a short note); consent ticked once covers every face from the sheet, same as today; the original sheet image itself is not saved as an element. A camera photo has no items and nothing changes.

## Plan

1. references.tsx: readSchema gets optional items.
2. On a read with items, swap the dropped reference for one per item (role, name, description, sure: true, forFace), forFace offset by faces already in the list.
3. Drop items over the per-role cap and say how many were left out.
4. drafts.ts schema unchanged (each item is an ordinary reference).

## Reason

A sheet saved as one face photo gave the image model panels and labels to copy; 5 of 7 stills failed on mvr_1797409539408_9874e8cd and those shots got invented faces.

## Related files

apps/iris/components/music-studio/references.tsx

## Acceptance criteria

Dropping a sheet with two people and a place shows 2 faces, their outfits linked to the right face, and 1 place, each with its cropped picture; a camera selfie still shows one face.

## Test steps

—

## Thread
2026-12-16T15:37:31+05:30 aquib N: created ticket, status: - -> open
2026-12-16T15:38:33+05:30 aquib N: status: open -> approved
2026-12-16T15:40:32+05:30 aquib N: Built in iris (uncommitted): elements/read items swap the dropped sheet for one reference per item (expandSheet in lib/music-studio/director-v2.ts, tested). Outfits map the sheet's forFace to the face's place in the whole list; an item over the per-role cap of 4, a duplicate picture, or an outfit whose face was left out is dropped and the person is told how many. A place item fills 'where' like a place photo. Camera photos (no items) unchanged. Not run end to end yet: needs the JET-548 backend running.
