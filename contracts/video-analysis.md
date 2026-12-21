---
owner: video-processing-backend
status: active
---

# /api/v1/video-analysis

Written for JET-577, so the director studio (JET-572) can measure a reference
video or a test render without running ffmpeg in music-jetkreate-backend. A
port of `scripts/rnd/analyzeVideo.ts` there: the same three passes and the same
definitions, minus the contact sheet. For frames, use `/api/v1/frame-extraction`
(`atSeconds` list + `maxWidth`).

**Synchronous by default** (see Async below). Expect seconds to tens of seconds for a ~6 minute music
video. Nothing is stored and nothing is cached: the download is deleted when
the answer is sent.

Requires `X-Service-Assertion`, minted exactly as for stitching. The body is
`extra="forbid"`.

## `POST /api/v1/video-analysis`

```jsonc
// request
{ "videoUrl": "https://…/video.mp4" }      // or "video_url"

// 200 — camelCase, numbers rounded to 2 dp
{
  "durationSeconds": 212.4,
  "cuts":   { "hard": 41, "soft": 63, "per20s": [5, 7, 6, …] },
  "shots":  { "count": 64, "medianSeconds": 2.84, "p10": 1.12, "p90": 6.4 },
  "motion": { "mean": 9.31, "per20s": [7.2, 11.05, …] },
  "palette": { "saturation": 41.7, "luma": 88.2, "darkSeconds": 3,
               "hueBuckets45deg": [12, 40, 22, 9, 30, 51, 18, 30] }
}
```

## Definitions

- **cuts**: a scene detection is a frame (scaled to 160px wide) whose
  `scene` score is above 0.12. Detections within 0.25s of the previous one
  belong to the same cut, so a dissolve counts once. `soft` counts cuts.
  `hard` counts cuts whose first detection scored above 0.3. `per20s[w]` is
  the number of cuts in `[20w, 20w+20)` seconds.
- **shots**: the gaps between cuts, from 0 to the duration. `count` is one
  more than `cuts.soft`. The percentiles are nearest-rank on the sorted lengths.
- **motion**: the mean luma difference between consecutive frames (0..255) at
  5 fps and 160px wide. This is a proxy for camera plus subject motion.
  `per20s` uses the same windows as `cuts.per20s`.
- **palette**: signalstats on 1 fps frames. `saturation` and `luma` are means.
  `darkSeconds` counts frames whose mean luma is below 16. Limited-range black
  *is* 16, so this is usually 0 (the same as the script). `hueBuckets45deg[b]`
  counts frames whose mean hue falls in `[45b, 45b+45)` degrees.

**One difference from the script:** `analyzeVideo.ts` undercounts `cuts.hard`.
It reads each detection's time twice but its score once, so the scores fall
out of step with the times. This endpoint pairs each time with its own score.
Every other field matches the script on the same file.

## Async — JET-588, D-149

The load balancer in front of this service cuts every request at 30 s, which a
long video's read outlasts. Add `"async": true` to the body and the answer is
**202** with a job (the `/api/v1/jobs` shape) instead:

```jsonc
// request
{ "videoUrl": "…", "async": true }
// 202
{ "job_id": "…", "workflow": "video_analysis", "status": "queued", "stage": "queued", … }
```

Poll `GET /api/v1/jobs/{job_id}` (same assertion, same workspace) every few
seconds until `status` is `completed` or `failed`:

- `completed`: `result` is exactly the 200 body above.
- `failed`: `error` is the `detail` the synchronous call would have answered
  with its 422/502/504.

The 401, the 422 for a field not defined here, and the 503 cap still
answer straight away, before any job exists. A job counts against the cap until
it settles. Jobs live in the job store like renders; a job whose process dies is
failed by the sweep (JET-321). Without `"async"`, nothing changes.

## Load

Every pass is an ffmpeg run and takes one of the process's `HEAVY_SLOTS`
(JET-511), the same slots stitching uses. Analysis passes share
`ANALYSIS_SLOTS` (default `HEAVY_SLOTS - 1`, at least 1). That keeps a slot
free for a render even during a burst of analyses. More than
`ANALYSIS_MAX_PENDING` analyses in flight (default 2) get a 503 straight away
instead of a queue. The limits are per process. The service runs one uvicorn
worker; if that changes, divide the slots by the worker count.

## Errors

| status | when |
|---|---|
| 401 | no assertion, or an invalid, expired or replayed one |
| 422 | a field not defined here, a file over 1 GiB, or a file that is not a readable video |
| 502 | the `videoUrl` could not be fetched |
| 503 | `ANALYSIS_MAX_PENDING` analyses already running; honour `Retry-After` |
| 504 | an ffmpeg pass ran past `MEDIA_TIMEOUT_SECONDS` and was killed |
