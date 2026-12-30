---
id: JET-614
title: Mobile parity 5: keep unfinished drafts, and show what the quality checks caught
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: review
created: 2026-12-26T15:33:19+05:30
updated: 2026-12-30T14:37:49+05:30
decisions: 
---

## Request

Do not lose choices when the app closes, and show before-and-after for reshot scenes.

## Understanding

Checked 2026-12-30: can be built now. Stopping at the good part (JET-658): GET render/:id/quality sends only addresses, so for the 'after' take read goodSeconds from the same shot in the render status, as JET-660 does. The 'before' take plays whole, because it is there to show the fault; do not autoplay one whose kind is photo, since it shows the person's own photo.

Drafts live only in memory; leaving loses them, after a warning. Web keeps up to five for a week in browser storage, so drafts do not move between devices in either app; moving them to the server would be a separate request. Quality results are in the render status (rejectedTakes) and GET render/:id/quality. Assumption: device storage is enough for now. JET-371 (Android closing the app during the file picker) makes this matter more. Rules: the backend stays additive, the build in App Review needs none of this, and no backend change is required. Works against today's server. JS only, so it can go out over the air to builds with the same fingerprint. Code: simple, small files, short comments.

## Plan

1. Save the draft on device after each change; five at most, a week untouched, dropped once filming starts, as web.
2. Home: 'Keep creating' for saved drafts.
3. Restore after the app is closed during the file picker.
4. Finished film: what we caught, with before and after.

## Reason

Web and mobile should offer the same things (dev, 2026-12-26). Found by comparing the code of both apps and walking the app in the emulator.

## Related files

src/features/create/create-context.tsx, src/app/(create)/_layout.tsx, src/app/(app)/index.tsx, src/features/video

## Acceptance criteria

Close the app on Ready and reopen: every choice is still there. A film with a reshot scene shows both takes and why.

## Test steps

1. Pick a song, choose a director and another place, go on to Ready, then close the app completely and open it again. Home shows the song under "Keep creating" with "Ready" below it. Tap it: it opens on Ready, and going back shows every choice as you left it.
2. Leave a song half way: nothing is asked, and it is on Home. Make pictures for one song on People and places; another song does not show them.
3. With five unfinished songs, tap + New: it asks before the oldest one is replaced. "Not now" keeps all five.
4. Hold a song under "Keep creating" to delete it. Start filming or preview another: it leaves the row and shows with your videos.
5. Open a finished film that had a shot filmed again. A Fixed tab shows the reason, with Before and After. After stops where its good part ends; a Before marked "shows your photo" opens paused. A film with nothing caught has no Fixed tab.

## Thread
2026-12-26T15:33:19+05:30 aquib N: created ticket, status: - -> open
2026-12-30T12:33:42+05:30 aquib N: Understanding or plan updated 2026-12-30 while preparing batch 7; still waiting for approval.
2026-12-30T14:01:53+05:30 aquib N: status: open -> approved
2026-12-30T14:04:47+05:30 aquib N: Found while preparing this: web has no before-and-after view, only counts and 'Fixed', so that half is new design. The poll no longer carries rejectedTakes for shots (planViewV1.ts), although the contract still says so; GET render/:id/quality has everything. Picture sets are stored under one key for all drafts, so keeping several drafts needs a key per draft.
2026-12-30T14:37:40+05:30 aquib N: status: approved -> in_progress
2026-12-30T14:37:49+05:30 aquib N: status: in_progress -> review
