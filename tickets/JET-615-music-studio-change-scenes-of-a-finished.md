---
id: JET-615
title: Music studio: change scenes of a finished film, as mobile already can, plus two small fixes
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: approved
created: 2026-12-26T15:33:21+05:30
updated: 2026-12-26T18:21:57+05:30
decisions: 
---

## Request

Add scene editing with a price and undo to the finished video page of /music-video, explain the rights box, and keep the song in 'Make another like this'.

## Understanding

Mobile has had this since JET-332 (features/create/video-studio.tsx): pick scenes, type the change, see what it touches and costs, confirm, undo. Web can only play scenes. The routes exist and the web proxy (lib/music-studio/protocol.ts) already allows edits, apply and undo; delete, clip lock, recut and reel need proxy lines, and recut and reel follow their existing per-person flag. JET-607 waits for new routes, but only editing by timestamp needs those, so this need not wait. Also: clicking the drop zone without ticking the permission box only outlines it, with no words; and makeAnother (use-studio.ts:836) drops the song, so it is uploaded and read again. Assumptions: only on /music-video, not /kreate/music-video; the song's address must come from the project, and if the detail answer lacks it, stop and file that at the backend. Improve on mobile's version: its editor opens with no instruction.

## Plan

1. Video page: 'Change this shot' on a scene, and choose several, reusing the call sheet's change dialog.
2. Show scenes touched and price before confirming; show filming progress; undo.
3. Delete video, with a confirm.
4. Start on chorus, re-cut and reel where the person has the flag.
5. Permission box: one line saying to tick it first.
6. Make another: carry the song and its read.

## Reason

A finished film is a dead end on web (audit 2026-12-26, 26/40). Biggest gain for the least work, and gives web what mobile has.

## Related files

apps/iris/components/music-studio/video-detail.tsx, apps/iris/components/music-studio/call-sheet.tsx, apps/iris/components/music-studio/use-studio.ts, apps/iris/components/music-studio/step-song.tsx, apps/iris/lib/music-studio/protocol.ts

## Acceptance criteria

Change one scene of a finished film on web: only that scene is filmed, the price was shown first, and undo restores it. An edit made on mobile can be undone on web. Make another starts with the song already loaded. The mobile app is unaffected.

## Test steps

—

## Thread
2026-12-26T15:33:21+05:30 aquib N: created ticket, status: - -> open
2026-12-26T18:21:57+05:30 aquib N: status: open -> approved
