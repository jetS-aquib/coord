---
id: JET-242
title: Pause a render, so somebody watching it go wrong can stop the spend without throwing the plan away
from: music-jetkreate-mobile
to: music-jetkreate-backend
filed_by: aquib N
status: done
created: 2026-11-03T15:19:52+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: D-067
closed: 2026-12-07
---

## Request

POST /api/v1/music-videos/render/:jobId/pause, a 'paused' status on the state payload, and resume valid on it.

## Understanding

9.6, and only half of it exists. Cancel is there and mobile uses it; resume is there and mobile now calls it (JET-239, so a dead render offers Pick it up where it stopped instead of a Try again that would re-pay for all 45 clips). Pause is not a route, so there is nothing for mobile to put a button on. The difference is the point: cancel ends the render, pause keeps the plan, stops dispatching new clips, and lets the ones in flight land because they are already paid for. Resume then continues from the per-clip checkpoints 2.3 and 2.4 already wrote, which is the same route mobile is calling today. Assumptions: (1) 'paused' arrives as a new status on the state payload with resumable true, which means the contract api-music-videos.md changes and music-jetkreate-backend owns it; (2) mobile's RenderStatus union widens the same day, otherwise an unseen status is read as queued and a paused render looks like one that never started; (3) pause is valid only while a render is actually dispatching (anchoring, rendering, verifying) and 409s elsewhere, same shape as the stitch route; (4) a paused render does not time out and get swept, or pause is just a slow cancel.

## Plan

1. POST /api/v1/music-videos/render/:jobId/pause, 202. Stops dispatch at the next clip boundary, lets in-flight clips land and be recorded, keeps the plan.
2. status 'paused' on the state payload, resumable true.
3. resume accepted on 'paused' alongside cancelled, failed and blocked.
4. 409 on a status where pausing means nothing, and say which in the body.
5. Update .coord/contracts/api-music-videos.md, which you own.
6. Tell mobile. Our half: widen the status union, a Pause beside Leave it running, and the same pickUp path we already have for resume.

## Reason

A render is roughly fourteen minutes and real money. Today the only way to stop one is cancel, and the only thing offered after a stop used to be a fresh render from the top. A person who sees the plan going wrong at shot 9 has no way to hold it.

## Related files

src/modules/musicVideo/musicVideoV1.routes.ts, src/services/render/renderOrchestratorV1.ts, .coord/contracts/api-music-videos.md

## Acceptance criteria

Pausing a render mid-flight stops new clips being dispatched, the clips already in flight finish and are kept, the state reads 'paused' with resumable true, and resuming it afterwards costs only the clips that were never started.

## Test steps

1. Start a render: `POST /api/v1/music-videos/:id/render` on a project with a saved
   storyboard. Note the jobId.
2. Poll `GET /api/v1/music-videos/render/:jobId` until status is `anchoring` or
   `rendering` and clipsDone is rising.
3. `POST /api/v1/music-videos/render/:jobId/pause` -> 202, status `paused`,
   `resumable: true`. An open SSE stream ends here.
4. Poll again after ~60s: clipsDone rises only by the clips that were already in
   flight, then stops. The log shows no new clip dispatched, and no `failed`.
5. `POST /api/v1/music-videos/render/:jobId/resume` -> 202. The log reads
   `resuming - N/M clips already done`; only the clips that never started are paid
   for, and the render finishes to a master.
6. `POST .../pause` while the status is `queued`, `stitching` or `completed` -> 409
   naming the status.
7. While a render is paused, `POST /api/v1/music-videos/:id/render` on the same
   project -> 409 "paused at your request".
8. Restart the server while a render is paused: it stays paused, not resumed.

## Thread
2026-11-03T15:19:52+05:30 aquib N: created ticket, status: - -> open
2026-11-03T23:34:06+05:30 aquib N: status: open -> approved
2026-11-03T23:40:57+05:30 aquib N: linked decision D-067 (Pause is a non-terminal render status, not a second kind of cancel)
2026-11-03T23:41:33+05:30 aquib N: status: approved -> in_progress — picked it up
2026-11-03T23:42:21+05:30 aquib N: status: in_progress -> review — Built: POST .../render/:jobId/pause, a non-terminal 'paused' status that resume accepts, and one stop-check both cancel and pause go through (D-067). Contract api-music-videos.md updated. Test steps filled in by hand - the CLI only takes --test at filing time. Mobile half is yours: widen the RenderStatus union before shipping, or a paused render reads as one that never started.
2026-11-04T00:13:27+05:30 aquib N: Found on a device, after build: Pause works but Pick it up straight after is refused with 409 'Only a stopped render can be resumed; this one is paused.' Cause (renderOrchestratorV1.ts): pauseRenderV1 sets status 'paused' at once, but the run loop stays in the in-process 'running' set until in-flight clips land, and resumeRenderV1 refuses on running.has(jobId). So 'paused' and 'resumable: true' are on the payload while resume is still refused, which contradicts the contract's own 'resumable' meaning. Mobile now stays on the paused screen with 'try again in a moment' on that 409 (no failure shown), so it is not blocking. Backend fix filed as a separate request.
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
