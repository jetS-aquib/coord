---
owner: video-processing-backend
status: active
---

# /api/v1/video-fetch

Written for JET-579 (D-145). The director studio takes public YouTube links
as reference videos. This copies one into our bucket, so
`/api/v1/video-analysis` and `/api/v1/frame-extraction` read it like any
upload. **The caller deletes the copy** after reading; this service never does.

**Synchronous by default** (see Async below). A probe (a second or two), then the download: seconds to a
minute for a music video at 720p. Requires `X-Service-Assertion`, minted as
for stitching. The body is `extra="forbid"`.

## `POST /api/v1/video-fetch`

```jsonc
// request — "url", "video_url" or "videoUrl"
{ "url": "https://www.youtube.com/watch?v=jNQXAC9IVRw" }

// 200
{ "videoUrl": "https://storage.googleapis.com/<GCS_BUCKET>/<GCS_PREFIX>/references/<uuid>.mp4",
  "durationSeconds": 19.06 }
```

- **Only** `https://www.youtube.com/watch?v=<11-character id>` (or
  `youtube.com`). Normalise `youtu.be`, shorts, `m.` and `music.` links
  before sending. Anything else is 422, so the service can't be pointed at
  another host (D-145). The link is rebuilt from the id, so a playlist or a
  start time is ignored.
- **Public or unlisted videos only.** No cookies and no sign-in. Private,
  members-only, age-restricted (18+), removed, live and upcoming videos
  are 422, and are refused before anything is downloaded.
- **Capped at 10 minutes and 200 MB.** The length is checked before
  downloading. The size is checked as it downloads.
- **At most 720p, mp4** with its audio. Analysis reads 160px and frames are
  taken at 384px, so more resolution buys nothing.
- `videoUrl` is the plain object URL, the same form an upload has, so read
  it and delete it exactly as you do an upload. `durationSeconds` is ffprobe's
  value for the copy.

## Async — JET-588, D-149

The load balancer in front of this service cuts every request at 30 s, which a
long video's copy outlasts. Add `"async": true` to the body and the answer is
**202** with a job (the `/api/v1/jobs` shape) instead:

```jsonc
// request
{ "url": "…", "async": true }
// 202
{ "job_id": "…", "workflow": "video_fetch", "status": "queued", "stage": "queued", … }
```

Poll `GET /api/v1/jobs/{job_id}` (same assertion, same workspace) every few
seconds until `status` is `completed` or `failed`:

- `completed`: `result` is exactly the 200 body above.
- `failed`: `error` is the `detail` the synchronous call would have answered
  with its 422/502/504.

The 401, the 422 for a field not defined here, the 422 for a link that is not a YouTube watch link, and the 503 cap still
answer straight away, before any job exists. A job counts against the cap until
it settles. Jobs live in the job store like renders; a job whose process dies is
failed by the sweep (JET-321). Without `"async"`, nothing changes.

## Load

Downloads run `FETCH_SLOTS` at a time (default 1). Above `FETCH_MAX_PENDING`
fetches in flight (default 2), a new one gets 503 with `Retry-After` straight
away. A fetch is network work, not CPU, so it does not take a `HEAVY_SLOTS`
slot (JET-511): it never holds up a render. yt-dlp's merge of video and audio
is a stream copy, not an encode. The limits are per process.

## Errors

| status | when |
|---|---|
| 401 | no assertion, or an invalid, expired or replayed one |
| 422 | not a YouTube watch link; not public; over 10 minutes or 200 MB; live; a field not defined here |
| 502 | YouTube or the network failed (including YouTube's "confirm you're not a bot" check), or the copy could not be stored |
| 503 | `FETCH_MAX_PENDING` fetches already running; honour `Retry-After` |
| 504 | the download ran past `MEDIA_TIMEOUT_SECONDS` and was killed |

yt-dlp breaks when YouTube changes. The fix is a newer yt-dlp, which a
rebuild of the image picks up (the requirement has no upper bound).
