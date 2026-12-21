---
id: JET-588
title: video-analysis and video-fetch: answer 202 with a job, so long videos stop failing at the load balancer's 30 s
from: music-jetkreate-backend
to: video-processing-backend
filed_by: aquib N
status: review
created: 2026-12-21T16:02:47+05:30
updated: 2026-12-22T00:50:48+05:30
decisions: D-148, D-149
---

## Request

Let the music backend start a video read (POST /api/v1/video-analysis) and a YouTube copy (POST /api/v1/video-fetch) without holding the request open, then poll GET /api/v1/jobs/{id} for the result, the same way renders work. Keep today's synchronous behaviour for any caller that does not ask for the new one.

## Understanding

1. The 504 comes from the GCP load balancer (requests arrive from 35.191.x), not from video-processing; the analysis itself is fine, just longer than 30 s on staging hardware.
2. Assumption: reuse the existing job machinery (JobService, GET /api/v1/jobs/{id} and /result) rather than inventing a second polling route. The job's result carries exactly today's VideoAnalysisResponse / VideoFetchResponse body.
3. Assumption: opt-in per request, e.g. body field "async": true -> 202 JobResponse; without it the endpoints behave exactly as now (additive, nothing else breaks). If the owner prefers separate paths, that is fine, just say which.
4. Assumption: the existing caps (analysis_max_pending, fetch_max_pending) and their 'Busy' answer stay; a 202 job counts against the same cap while it runs.
5. Errors that today are 422/502/504 become a failed job with the same detail text, so the console can keep showing 'Couldn't read: <reason>'.
6. Jobs are workspace-scoped like renders; the music backend already sends workspaceId 'director-studio'.
7. Music-backend side (directorStudioV1.ts + video-api.service.ts: start with async, poll the job every few seconds, give up after ~10 min) is done in this same request by whoever picks it up.

## Plan

1. video-processing: add the opt-in async flag to the video-analysis and video-fetch request schemas.
2. video-processing: when set, register a job, run today's handler body in the background, store the response (or error detail) on the job, return 202 JobResponse.
3. video-processing: tests for 202 + poll to completed, poll to failed with detail, and the sync path unchanged.
4. Update contracts video-analysis.md, video-fetch.md (and fill in the job shape in video-jobs.md for these two).
5. music backend: video-api.service.ts gets startVideoAnalysis/startVideoFetch + a shared waitForJob poll; directorStudioV1.ts uses them.
6. Check end to end on staging with the 2:41 video above.

## Reason

On staging (now treated as prod) the Google load balancer in front of mcn-video-processing.jetkreate.com cuts every request at 30 s, and we cannot change that timeout. Reading a 2:41 YouTube video (n86cMw_SyWU) failed twice on 2026-12-21: video-fetch finished in 17 s, then video-analysis was cut at exactly 30 s with 504 'stream timeout' / 'upstream request timeout'. Locally the read takes ~19 s on a shorter video, so any normal-length music video will fail. video-fetch will hit the same wall on longer videos.

## Related files

video-processing-backend: app/api/v1/routes/video_analysis.py, app/api/v1/routes/video_fetch.py, app/schemas/video_analysis.py, app/services/job_service.py; music-jetkreate-backend: src/modules/video/video-api.service.ts, src/pipeline/direction/directorStudioV1.ts; .coord/contracts/video-analysis.md, video-fetch.md, video-jobs.md

## Acceptance criteria

In the console (Tuning > Directors > References) the 2:41 YouTube video https://www.youtube.com/watch?v=n86cMw_SyWU reads successfully on staging, with no 504. A call without the async flag answers exactly as before.

## Test steps

1. Deploy video-processing-backend first (the music backend now sends "async": true, which the old service refuses with 422), then music-jetkreate-backend.
2. In the console open Tuning > Directors > References and add https://www.youtube.com/watch?v=n86cMw_SyWU. It should read successfully after a minute or so, with no 504.
3. In the video-processing logs you should see POST /api/v1/video-fetch and /api/v1/video-analysis answer 202, then GET /api/v1/jobs/<id> polls every ~3 s until completed.
4. Add a link that is not public (e.g. https://www.youtube.com/watch?v=aaaaaaaaaaa): the console shows "Couldn't read: …unavailable…", not a timeout.
5. A call without "async" (e.g. curl with an assertion, body {"url": "<link>"}) still answers 200 with {videoUrl, durationSeconds} as before.

## Thread
2026-12-21T16:02:47+05:30 aquib N: created ticket, status: - -> open
2026-12-21T16:02:53+05:30 aquib N: linked decision D-148 (Video reads go async (202 + job poll) instead of raising the load balancer timeout)
2026-12-21T16:03:06+05:30 aquib N: linked decision D-149 (Video reads go async (202 + job poll) instead of raising the load balancer timeout)
2026-12-22T00:43:49+05:30 aquib N: status: open -> approved
2026-12-22T00:50:47+05:30 aquib N: status: approved -> in_progress
2026-12-22T00:50:48+05:30 aquib N: status: in_progress -> review
