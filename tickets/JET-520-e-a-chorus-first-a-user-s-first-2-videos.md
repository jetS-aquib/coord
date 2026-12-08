---
id: JET-520
title: E-A chorus first: a user's first 2 videos default to the 30s hook window, Film now, and a 'Make the full song' fake door, 50/50 by PostHog flag
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: open
created: 2026-12-08T11:47:45+05:30
updated: 2026-12-08T11:47:45+05:30
decisions: 
---

## Request

Behind a PostHog flag (50/50 by user), a user's first 2 videos default to the hook window preset, skip the director and direction screens using the top-ranked director (Customise stays), and make Film now the primary button. A finished chorus video shows a 'Make the full song' button that only logs full_song_requested and says we'll let them know. Also fix the video_shared over-count so share rate can be measured. Details: docs/strategic-audit/15 §4 E-A.

## Understanding

No backend change; every endpoint exists. Assumptions: (1) song-window.ts's 'hook' preset is the chorus window to default to. (2) 'First 2 videos' is counted from the user's library count already on the client. (3) The full-song button is a fake door for this test; the team fulfils requests by hand. (4) video_shared should fire only when the share sheet completes, with save-to-gallery logged separately as saved_to_gallery. (5) Ships by OTA (D-094) unless a native change is needed.

## Plan

1. Add PostHog flag chorus-first. 2. When on and the user has fewer than 2 videos: default window = hook, director = top ranked, skip the brief screen, primary CTA = Film now. 3. Add the 'Make the full song' button on finished chorus videos, logging full_song_requested. 4. Split video_shared into share_sheet_completed and saved_to_gallery. 5. OTA to production.

## Reason

A full-song first video costs $11.81 and takes about 11 minutes. A 30s chorus costs about $2.5 and is what gets posted to Reels and Status. Need to know whether chorus-first converts and shares at least as well, and whether people want the full song after it.

## Related files

src/features/create/song-window.ts, src/app/(create)/audio.tsx, src/app/(create)/director.tsx, src/app/(create)/ready.tsx, src/app/(app)/video/[id]/index.tsx, src/lib/analytics.ts

## Acceptance criteria

Go: share rate at least matches control, finished-video rate up at least 20% relative, median time to first video at most 5 min, and at least 20% of chorus-first users tap Make the full song. No-go: share rate down more than 20% relative.

## Test steps

—

## Thread
2026-12-08T11:47:45+05:30 aquib N: created ticket, status: - -> open
