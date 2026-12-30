---
id: JET-613
title: Mobile parity 4: read and change the story, and talk to the director, before filming
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: review
created: 2026-12-26T15:33:17+05:30
updated: 2026-12-30T14:16:41+05:30
decisions: 
---

## Request

Show the story on the call sheet and let people change it in words.

## Understanding

Checked 2026-12-30: still needed, nothing of it is on mobile yet, and it can be built now. The new story writer (JET-663) keeps one card for each part of the song, so this screen will not have to change for it.

Web has this (writers-room.tsx). GET/PATCH render/:id/treatment and GET/POST render/:id/director/messages exist; 404 means not offered, so hide it. The answer is a proposal, applied and undone the same way as mobile's edit bar, so reuse that. On a phone it sits behind 'More control', closed by default. Rules: the backend stays additive, the build in App Review needs none of this, and no backend change is required. Works against today's server. JS only, so it can go out over the air to builds with the same fingerprint. Code: simple, small files, short comments.

## Plan

1. Types and calls for treatment and messages.
2. Story cards, one per part of the song, editable.
3. Director chat that returns a proposal; reuse the proposal sheet and undo.
4. Hidden on 404.

## Reason

Web and mobile should offer the same things (dev, 2026-12-26). Found by comparing the code of both apps and walking the app in the emulator.

## Related files

src/lib/generation.ts, src/app/(create)/plan.tsx, src/features/create/edit-bar.tsx

## Acceptance criteria

A story change made on the phone shows on web and the other way round. Nothing is filmed without the proposal being accepted.

## Test steps

1. Start a video with "review the plan first" on. On the call sheet, open More control: the story shows one card for each part of the song, with names and no @image tags.
2. Change "Where" on one part and tap See what this changes: it lists the shots that change. Not now changes nothing. Do it again and tap Make the change: the card and that part's place show the new words.
3. Open the same film's call sheet in Iris: the change is there. Change the story in Iris, then close and open More control on the phone: it shows there too.
4. Ask the director "make the chorus happen at night": a reply and a proposal come. Accept it, then undo it under "changes made": the card goes back.
5. Change only The image that returns: the sheet says no shot changes with it, and it can still be accepted.

## Thread
2026-12-26T15:33:17+05:30 aquib N: created ticket, status: - -> open
2026-12-30T12:33:42+05:30 aquib N: Understanding or plan updated 2026-12-30 while preparing batch 7; still waiting for approval.
2026-12-30T14:01:49+05:30 aquib N: status: open -> approved
2026-12-30T14:16:41+05:30 aquib N: status: approved -> in_progress
2026-12-30T14:16:41+05:30 aquib N: status: in_progress -> review
