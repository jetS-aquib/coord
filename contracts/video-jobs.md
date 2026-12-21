---
owner: video-processing-backend
status: stub
---

# /api/v1/jobs

**stub: needs review** — generated during onboarding from route scanning
(`app/api/v1/routes/jobs.py`).

Job state is the authoritative record of a render. Callers settle by polling it —
the finish callback is a latency optimisation and is allowed to be lost.

## Endpoints

- `GET /api/v1/jobs/{job_id}` — job state and the measurement stored for it.
- `GET /api/v1/jobs/{job_id}/result` — the finished artifact for a completed job.

## `GET /api/v1/jobs/{job_id}`

```jsonc
{
  "job_id": "…", "workflow": "clip_stitching_lyrics", // or video_analysis, video_fetch, …
  "status": "queued | running | completed | failed",
  "stage": "…", "output_file": "https://storage.googleapis.com/…" | null,
  "error": "…" | null, "created_at": "…", "updated_at": "…",
  "attempt_id": "…" | null, "workspace_id": "…" | null,
  "measurement": { … } | null,   // renders
  "result": { … } | null         // JET-588: video_analysis / video_fetch only
}
```

`result` holds the body the synchronous `/api/v1/video-analysis` or
`/api/v1/video-fetch` call answers; their jobs have no `output_file`, so
`/result` answers 404 for them. Read `result` from the job instead. Those jobs
send no outbound notification: poll.

## Notes

Other shapes are not documented yet. The owner fills these in; everyone else reads.

Both require `X-Service-Assertion` and return only jobs owned by the workspace in
the claims. There is also an outbound notification (`CREATOR_CALLBACK_URL`,
`iss: jetkreate-video-service`, `aud: creator-billing-internal`) that is off unless
configured; no onboarded repo implements the receiving endpoint yet.
