---
id: JET-512
title: Retry a 503/429 from the video service on submit, honouring Retry-After, instead of failing the render
from: video-processing-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-07T15:22:06+05:30
updated: 2026-12-08T12:23:29+05:30
decisions: D-125
---

## Request

When the video service is full it will answer 503 + Retry-After on segment-stitch, segment-concat, clip-stitching-*, song-read and lyric-transcription submits (JET-511). The music backend should wait and resubmit, not fail the render.

## Understanding

Only the submit side changes. Assumes postWithCallback / the submit helpers are where every video-service POST goes, and that stitchInSegmentsV1's Promise.all of segment posts can each retry on their own. Assumes a ceiling (e.g. 10 minutes total) after which the render fails as today. Song-read already re-asks every 60s, so it may only need to treat 503 as 'not yet'.

## Plan

1. In the video-api submit path: on 503/429, read Retry-After (default 15s, capped 60s), wait, resubmit; give up after ~10 min
2. Log [VideoApiService] busy, retrying in Ns so it shows in render timing
3. Song-read: treat 503 like a pending answer
4. Test with a stub returning 503 twice then 202

## Reason

JET-511 adds a queue cap so the shared 4 vCPU box degrades instead of crashing. video-api.service.ts retries polls on 5xx/408/429 (line 726) but I see no retry on the POSTs, so a 503 on submit would fail a user's render. The cap stays off until this ships.

## Related files

src/modules/video/video-api.service.ts,src/services/render/renderOrchestratorV1.ts

## Acceptance criteria

With the video service stubbed to answer 503 + Retry-After: 5 twice, a render waits ~10s and completes; after the ceiling it fails with a clear busy message

## Test steps

1. `npx vitest run src/modules/video/busyRetry.test.ts`: 4 pass (503 then 429 then accepted; busy message after 10 min; 502 not retried; Retry-After parsing).
2. Start the video service locally with `MAX_PENDING_JOBS=1` and this backend pointed at it.
3. Start two renders at once. The second one's log shows `[VideoApiService] busy on /api/v1/segment-stitch, retrying in 30s` (or song-read) and the render still completes once the first frees up.
4. Cancel a render while it is waiting on busy: it stops straight away and does not resend.

## Thread
2026-12-07T15:22:06+05:30 aquib N: created ticket, status: - -> open
2026-12-08T11:54:40+05:30 aquib N: linked decision D-125 (Load limits stay in-process (semaphore + pending-job counter + caller retry), no Pub/Sub, until the video service scales horizontally)
2026-12-08T11:54:44+05:30 aquib N: D-125: when the busy retry goes into post(), also put '// D-125' on the jobWaiters map in postWithCallback. It is in-memory too and breaks with more than one music-backend instance.
2026-12-08T11:55:07+05:30 aquib N: status: open -> approved
2026-12-08T12:23:29+05:30 aquib N: status: approved -> in_progress
2026-12-08T12:23:29+05:30 aquib N: status: in_progress -> review — Built: every video-service POST goes through post(), which now waits out a 503/429 (Retry-After, default 15s, max 60s) and resends, for up to 10 min, then fails with 'Video service busy'. 502/504 are not retried, since the job may have been accepted. Song-read and transcription are covered by the same path, so plan step 3 was dropped and renderOrchestratorV1.ts was not touched. Cancelling stops the wait. Marked D-125 on jobWaiters. Uncommitted.
