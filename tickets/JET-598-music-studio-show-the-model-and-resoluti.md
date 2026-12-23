---
id: JET-598
title: Music studio: show the model and resolution on That's a wrap and the video page
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: review
created: 2026-12-23T13:22:55+05:30
updated: 2026-12-23T13:27:49+05:30
decisions: 
---

## Request

Add the model and resolution to the facts line on the That's a wrap screen and on the video detail page, e.g. '0:10 · 2 shots · Tall · Best · Omni · 1080p'. The music backend sends a new field, additive only: filmedOn = { model: 'omni', label: 'Omni', resolution: '1080p' } or null. It is on (1) the render status, top level, both the polling read and the SSE stream, and (2) GET /api/v1/music-videos/:id/detail as video.filmedOn. Show label and resolution exactly as sent; never map the model id yourself, because the catalog can add models.

## Understanding

Display only. The field is MISSING on a server that does not have it yet, and null on a video with no render, so it must be optional and nullable; then the line reads exactly as it does today. Old videos report 720p, which is what they were filmed at. No other Iris screen changes.

## Plan

1. lib/music-studio/types.ts: add filmedOn as an optional, nullable object to the render schema and to video in the detail schema. 2. step-working.tsx: append label and resolution to the facts passed to WrapShowcase (wrap.tsx already drops empty facts). 3. video-detail.tsx: append both to the ms-meta line, filtering out empties. 4. Tests: field present, missing, null.

## Reason

Asked by the dev on 2026-12-23: people should see which model and resolution made their video. Best now films at 1080p and Draft/Standard at 720p (JET-597), and nothing on screen says so.

## Related files

apps/iris/lib/music-studio/types.ts, apps/iris/components/music-studio/step-working.tsx, apps/iris/components/music-studio/video-detail.tsx

## Acceptance criteria

A new Best video on Omni shows 'Omni · 1080p' on both screens. An older video shows 'Omni · 720p' on its page. Against a server without the field, both screens look as they do today with no error.

## Test steps

1. Open /music-video and click a new Best video made on Omni: the line under the title ends "Best · Omni · 1080p".
2. Click an older video: the line ends "Omni · 720p".
3. Make a short video and wait for "That's a wrap": its facts line ends with the same model and resolution.
4. Until the backend change is live on prod, prod shows both lines as before, with no error.

## Thread
2026-12-23T13:22:55+05:30 aquib N: created ticket, status: - -> open
2026-12-23T13:23:50+05:30 aquib N: status: open -> approved
2026-12-23T13:27:49+05:30 aquib N: status: approved -> in_progress
2026-12-23T13:27:49+05:30 aquib N: status: in_progress -> review — Built, not committed yet. Seen on localhost with real videos on both screens; without the field the video page reads as before.
