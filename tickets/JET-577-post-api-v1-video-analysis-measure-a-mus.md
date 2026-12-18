---
id: JET-577
title: POST /api/v1/video-analysis: measure a music video (cuts, shots, motion, palette) so the backend runs no ffmpeg
from: music-jetkreate-backend
to: video-processing-backend
filed_by: aquib N
status: approved
created: 2026-12-18T14:48:05+05:30
updated: 2026-12-18T14:49:06+05:30
decisions: 
---

## Request

Move the video measurement used by the director studio (JET-572) out of the Node backend: every ffmpeg process should live in video-processing so that app scales on its own. Build it for the best concurrency one instance can give, with semaphores.

## Understanding

A new synchronous endpoint, POST /api/v1/video-analysis, body {video_url} (extra=forbid), same X-Service-Assertion auth as frame-extraction. It ports scripts/rnd/analyzeVideo.ts in music-jetkreate-backend (read it: three ffmpeg passes, no contact sheet) and returns camelCase JSON: {durationSeconds, cuts:{hard, soft, per20s[]}, shots:{count, medianSeconds, p10, p90}, motion:{mean, per20s[]}, palette:{saturation, luma, darkSeconds, hueBuckets45deg[8]}}, rounded to 2 dp. Definitions as in that file: soft cut = scene score > 0.12, hard > 0.3, detections within 0.25s are one cut; shots = gaps between soft cuts; motion = mean tblend difference YAVG at 5fps, 160px wide; palette from signalstats at 1fps. Frames are NOT part of it: the backend already gets them from /api/v1/frame-extraction (atSeconds list + maxWidth). Nothing stored. Videos are music videos, up to ~6 min; assume a few per hour from admins, but the same limiter must protect stitching and frame extraction from it. Concurrency (assumptions, correct me): one process-wide asyncio.Semaphore (or a small limiter module) that EVERY ffmpeg/ffprobe call in the app goes through, sized from an env var defaulting to the CPU count; ffmpeg run with asyncio.create_subprocess_exec, never blocking the event loop or a threadpool; the three passes of one analysis run concurrently but each takes a permit; a separate, smaller cap for analysis so it can never take all permits from stitching; when the wait would be too long, 503 with Retry-After instead of queueing forever; a per-process timeout that kills ffmpeg; the download streamed to a temp file with a size cap and always deleted; if uvicorn runs N workers, the per-worker permits are cores/N.

## Plan

1. A shared ffmpeg limiter (semaphore + per-kind sub-caps + timeout + kill), used by all existing ffmpeg calls too.
2. POST /api/v1/video-analysis: stream video to temp (size cap), ffprobe duration, three passes concurrently through the limiter, compute the numbers, delete temp.
3. 503 + Retry-After when saturated; 422 for an unreadable video; 401 without assertion.
4. Contract .coord/contracts/video-analysis.md with the exact request/response.
5. Tests: numbers match analyzeVideo.ts on one sample within rounding; a burst of requests never exceeds the permits; stitching still gets permits during an analysis burst.

## Reason

Director studio reads trending reference videos and scores test renders by how they are cut. That needs ffmpeg; the dev wants all ffmpeg in one app so ffmpeg infra scales separately from the API.

## Related files

app/routers (new video_analysis), the existing ffmpeg call sites, .coord/contracts/video-analysis.md

## Acceptance criteria

The backend's director studio reads a reference video and scores a test render through this endpoint with no ffmpeg in Node; numbers match scripts/rnd/analyzeVideo.ts on the same file; a 20-request burst keeps concurrent ffmpeg at or under the configured permits and stitching keeps running.

## Test steps

—

## Thread
2026-12-18T14:48:05+05:30 aquib N: created ticket, status: - -> open
2026-12-18T14:49:06+05:30 aquib N: status: open -> approved
