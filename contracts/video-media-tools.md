---
owner: video-processing-backend
status: active
---

# /api/v1/audio-slice, /api/v1/media-measure, /api/v1/panel-crop, /api/v1/sound-over-clip

Written for JET-604 (D-158), so music-jetkreate-backend can drop its own ffmpeg
(JET-605). Four small media steps. Nothing that existed before changed.
For single frames or a list of frames, use `/api/v1/frame-extraction`.

All four need `X-Service-Assertion`, minted as for stitching. Bodies are
`extra="forbid"`: a field not listed here is a 422.

**Use `"async": true` on anything a render waits for.** The steps are short, but
they wait for an ffmpeg slot when a stitch is running, and the load balancer
cuts a request at 30 s. See Async.

**URLs in answers are signed** and last `GCS_SIGNED_URL_MINUTES` (default 60).
Copy the file into your own bucket if you will need it later, for a retake say.

## `POST /api/v1/audio-slice`

```jsonc
// request
{
  "audioUrl": "https://…/vocals.mp3",
  "startSeconds": 61.25,             // default 0
  "seconds": 7,                      // optional; absent = to the end of the file. Max 3600
  "silence": [                       // optional, up to 200
    { "start": 63.1, "end": 64.0 }   // the SOURCE FILE's clock, like startSeconds
  ],
  "output": "audio"                  // or "blackVideo"
}
// 200
{ "url": "https://…signed….mp3", "durationSeconds": 7.0 }
```

- `audio`: MP3, 128k. Mono stays mono; everything else is stereo.
- `blackVideo`: MP4, 1280x720 black at 24 fps, H.264, sound AAC 192k. The
  format that passed the December lip-sync tests (D-156). The picture runs to a
  whole frame, so it can end up to 42 ms after the sound.
- Only the ranges you list are silenced. This service never decides which voices
  to drop. Ranges may overlap or reach outside the slice.
- Each silenced edge fades over 10 ms **inside** the range, so there is no
  click and the sound outside it is unchanged.
- A slice that runs past the end of the file is filled with silence to the
  asked length. One that starts past the end is a 422.
- To convert a whole file to MP3 (a WAV, say), send only `audioUrl`.

## `POST /api/v1/media-measure`

```jsonc
// request
{ "mediaUrl": "https://…/clip.mp4", "brightness": true }   // brightness default false
// 200
{ "durationSeconds": 8.042, "brightness": 63.4 }           // brightness only when asked for
```

- Sound or video. Without `brightness` it only reads the length.
- `brightness`: mean luma of one frame a second at 64 px wide. Black is 16. The
  same filter as the music backend's `darkClipsV1`, so its line of 16 still holds.
  A file with no video is a 422.

## `POST /api/v1/panel-crop`

```jsonc
// request
{ "imageUrl": "https://…/still.png", "aspectRatio": "9:16", "max": 3 }
// 200
{ "urls": ["https://…signed….png", "…"] }
```

- For a still that came back as a grid. Panels come largest first, without any
  under half the largest. `[]` means no borders were found.
- `aspectRatio` is optional (absent = the still's own); `max` is 1 to 6, default 3.
- Each panel is cut to that shape from its centre and scaled to the still's width. PNG.
- A port of `panelCropV1.ts` with the same thresholds.

## `POST /api/v1/sound-over-clip`

```jsonc
// request
{ "videoUrl": "https://…/clip.mp4", "audioUrl": "https://…/slice.mp3" }
// 200
{ "url": "https://…signed….mp4", "durationSeconds": 7.04 }
```

Replaces the clip's own sound. The picture is copied, not re-encoded. The
result is as long as the picture: a shorter sound is filled with silence, a
longer one is cut.

## Async

As in video-analysis (JET-588, D-149): add `"async": true` and the answer is 202
with a job. Poll `GET /api/v1/jobs/{job_id}` until `completed` (`result` is
the 200 body) or `failed` (`error` is the `detail` of the error). The workflow
names are `audio_slice`, `media_measure`, `panel_crop`, `sound_over_clip`.
The 401, a 422 for a bad field, and the 503 still answer straight away.

## Errors

| status | when |
|---|---|
| 401 | no assertion, or an invalid, expired or replayed one |
| 422 | a bad field, a file over 512 MiB (64 MiB for a still), or a file that cannot be read |
| 502 | a URL could not be fetched, or the result could not be stored |
| 503 | `MEDIA_TOOLS_MAX_PENDING` (default 16) already running, all four counted together; honour `Retry-After` |
| 504 | ffmpeg ran past `MEDIA_TIMEOUT_SECONDS` and was killed |
