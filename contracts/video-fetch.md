---
owner: video-processing-backend
status: active
---

# /api/v1/video-fetch

Written for JET-579 (D-145). The director studio takes public YouTube links
as reference videos. This copies one into our bucket, so
`/api/v1/video-analysis` and `/api/v1/frame-extraction` read it like any
upload. **The caller deletes the copy** after reading; this service never does.

**Synchronous.** A probe (a second or two), then the download: seconds to a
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
