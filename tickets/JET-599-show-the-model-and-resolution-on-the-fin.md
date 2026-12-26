---
id: JET-599
title: Show the model and resolution on the finished screen and the video page
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: review
created: 2026-12-23T13:22:57+05:30
updated: 2026-12-26T19:04:30+05:30
decisions: 
---

## Request

Add the model and resolution to the finished-video screen (the app's version of That's a wrap) and to the facts line on the video detail page, e.g. '0:10 · Tall · Best · Omni · 1080p'. The music backend sends a new field, additive only: filmedOn = { model: 'omni', label: 'Omni', resolution: '1080p' } or null. It is on (1) the render status, top level, both the polling read and the SSE stream, and (2) GET /api/v1/music-videos/:id/detail as video.filmedOn. Show label and resolution exactly as sent; never map the model id yourself, because the catalog can add models.

## Understanding

Display only. The field is MISSING on a server that does not have it yet, and null on a video with no render, so it must be optional and nullable; then the line reads exactly as it does today. Old videos report 720p, which is what they were filmed at. The current TestFlight build ignores the field and keeps working, so this can ship in any later build.

## Plan

1. src/lib/video-detail.ts: add optional, nullable filmedOn to video. 2. src/lib/generation.ts: the same on the render status type. 3. src/features/video/video-about.tsx: append label and resolution to meta (it already filters empties). 4. src/app/(create)/working/[id].tsx: carry filmedOn into the 'done' status (set in three places: about lines 215, 238, 440) and show it under the title; where that path has no render status, leave it out. 5. Check the line at large text sizes and on a small phone.

## Reason

Asked by the dev on 2026-12-23: people should see which model and resolution made their video. Best now films at 1080p and Draft/Standard at 720p (JET-597), and nothing on screen says so.

## Related files

src/lib/video-detail.ts, src/lib/generation.ts, src/features/video/video-about.tsx, src/app/(create)/working/[id].tsx

## Acceptance criteria

A new Best video on Omni shows 'Omni · 1080p' on both screens. An older video shows 'Omni · 720p' on its page. Against a server without the field, both screens look as they do today with no crash.

## Test steps

1. Open a finished video. The line under the title ends with the model and resolution, e.g. "Omni · 720p" on an older one.
2. When a new Best film finishes, the "is ready" screen shows "Omni · 1080p" under the title.
3. Against a server that does not send filmedOn, both screens look as they did before.

## Thread
2026-12-23T13:22:57+05:30 aquib N: created ticket, status: - -> open
2026-12-26T18:22:20+05:30 aquib N: status: open -> approved
2026-12-26T19:04:30+05:30 aquib N: status: approved -> in_progress — built in 1f0f132
2026-12-26T19:04:30+05:30 aquib N: status: in_progress -> review — Committed as 1f0f132, not pushed. Tested on the Android emulator with a stub server; not yet on a real backend or iOS.
