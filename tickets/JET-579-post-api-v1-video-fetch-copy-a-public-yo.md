---
id: JET-579
title: POST /api/v1/video-fetch: copy a public YouTube video into our bucket for reference analysis
from: music-jetkreate-backend
to: video-processing-backend
filed_by: aquib N
status: review
created: 2026-12-18T16:56:08+05:30
updated: 2026-12-18T17:02:56+05:30
decisions: D-145
---

## Request

The admin console's director studio now takes public YouTube links as reference videos. Backend needs video-processing to fetch one into our GCS bucket, so the existing /video-analysis and /frame-extraction read it like any upload. Backend deletes the copy after reading.

## Understanding

Request: POST /api/v1/video-fetch { url } (also accept { video_url }). Backend only sends https://www.youtube.com/watch?v=<11-char id> (it normalises youtu.be, shorts, m. and music. links first). Response 200 camelCase { videoUrl: https://storage.googleapis.com/<GCS_BUCKET_NAME>/project_live/references/<uuid>.mp4, durationSeconds }. Assumptions: (1) yt-dlp added as a dependency in video-processing; (2) public videos only, no cookies or sign-in, so age-gated/private/members-only fail with 422; (3) cap at 10 minutes and 200 MB, refuse longer with 422 before downloading (yt-dlp --match-filter / probe first); (4) download at most 720p, mp4 (video+audio merged), since analysis only needs 384px frames and cut timing; (5) same concurrency posture as video-analysis (JET-511 HEAVY_SLOTS gate, a small FETCH_SLOTS sub-cap, max pending 2, then 503 + Retry-After); (6) temp file deleted with the request; video-processing does not delete the bucket copy, backend does. Legal note: downloading from YouTube is against YouTube's terms; we keep only the grammar (cuts, shot types) and delete the copy minutes later, admin-only tool. Recorded as a decision.

## Plan

1. Add yt-dlp to requirements and the Docker image (ffmpeg is already there for merging).
2. app/api/v1/routes/video_fetch.py: validate the URL host (youtube.com / youtu.be only), probe metadata (duration, availability), refuse >10 min with 422.
3. Download <=720p mp4 to a temp dir under the HEAVY_SLOTS gate + FETCH_SLOTS sub-cap; 503 + Retry-After when the queue is full.
4. Upload to project_live/references/<uuid>.mp4 in our bucket; return { videoUrl, durationSeconds }; delete the temp file.
5. Errors: 401 auth (same as video-analysis), 422 not public/too long/not YouTube, 502 fetch failed, 503 busy, 504 timeout.
6. Contract .coord/contracts/video-fetch.md (owner video-processing) and a test with a mocked yt-dlp.

## Reason

All downloading and ffmpeg work lives in video-processing (JET-577). YouTube needs yt-dlp; plain HTTP download can't read it.

## Related files

app/api/v1/routes/video_fetch.py, app/main.py (router), requirements.txt, Dockerfile, .coord/contracts/video-fetch.md

## Acceptance criteria

POST /api/v1/video-fetch with a public YouTube link returns a bucket URL that /api/v1/video-analysis can read; an 11-minute video returns 422; a private video returns 422; a third concurrent call beyond the cap gets 503 with Retry-After.

## Test steps

1. Offline: `.venv/bin/python -m pytest tests/test_video_fetch.py -q` passes (16). The full suite passes (798).
2. Rebuild the image (requirements.txt adds `yt-dlp[default,deno]`). POST /api/v1/video-fetch `{"url": "https://www.youtube.com/watch?v=jNQXAC9IVRw"}`. The 200 has `videoUrl` under `<GCS_PREFIX>/references/` and `durationSeconds` ≈ 19.06, and the object is in the bucket.
3. POST /api/v1/video-analysis with that `videoUrl`: 200. Then the backend deletes the object.
4. `https://www.youtube.com/watch?v=aqz-KE-bpKQ` (10m34s) gives 422 "the cap is 10". A private or removed video (e.g. `v=aaaaaaaaaaa`) gives 422 "Not a public video". `https://youtu.be/...` gives 422.
5. Fire 3 fetches at once. The third gets 503 with `Retry-After`.

Checked locally against real YouTube: steps 2's download (533 KB, 19.06s) and analysis, both refusals in step 4, and the host checks. The GCS upload was not run locally.

Notes: a fetch does not take a HEAVY_SLOTS slot. It is network work, so it never holds up a render; only FETCH_SLOTS (1) limits it. The ticket said "HEAVY_SLOTS gate + sub-cap". The deno JS runtime comes from pip (`yt-dlp[deno]`), so the Dockerfile is unchanged. Without deno, yt-dlp warns that YouTube formats may be missing. On a datacenter IP, YouTube may answer "confirm you're not a bot"; that comes back as 502, and the only fix would be cookies, which D-145 rules out. Worth watching on staging.

## Thread
2026-12-18T16:56:08+05:30 aquib N: created ticket, status: - -> open
2026-12-18T16:56:38+05:30 aquib N: linked decision D-145 (Director studio reads reference videos from YouTube and public GCS links; only grammar is kept)
2026-12-18T16:58:32+05:30 aquib N: status: open -> approved
2026-12-18T17:02:56+05:30 aquib N: status: approved -> in_progress
2026-12-18T17:02:56+05:30 aquib N: status: in_progress -> review — POST /api/v1/video-fetch via yt-dlp subprocess; YouTube watch links only; 10 min / 200 MB / 720p; FETCH_SLOTS, 503 past FETCH_MAX_PENDING; checked against real YouTube except the GCS upload; 798 tests pass
2026-12-18T17:25:15+05:30 aquib N: Checked end to end from the music backend against the local service: YouTube link -> video-fetch -> copy in gs://jetkreate/project_live/references/ -> video-analysis + frames + summary all work, GCS upload included. Two things before staging: (1) the endpoint is synchronous and D-074 says the Google load balancer cuts requests at 30s; the contract says a fetch can take up to a minute, so a longer video may 504 there and leave a copy nobody deletes. Check with a 4-5 minute video on staging; if it is cut, use the callback pattern from D-074. (2) still uncommitted in video-processing-backend.
