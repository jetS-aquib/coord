---
id: JET-534
title: Clip analysis endpoint: freeze, motion, flicker, in-clip cuts, face size/identity, head-vs-body yaw (POST /api/v1/clip-analysis)
from: music-jetkreate-backend
to: video-processing-backend
filed_by: aquib N
status: open
created: 2026-12-11T17:55:18+05:30
updated: 2026-12-11T17:55:18+05:30
decisions: 
---

## Request

A synchronous endpoint music-jetkreate-backend calls once per generated clip to get cheap pixel signals that a vision model misses: frozen tails, unrequested slow motion / near-static clips, flicker, hard cuts inside a clip, small/mushy faces, face identity drift vs reference faces, and heads turned past the neck limit.

## Understanding

Assumptions: (a) Same pattern as /api/v1/frame-extraction — X-Service-Assertion, extra=forbid, sync, nothing stored. (b) Endpoint returns numbers only; thresholds stay in music-jetkreate-backend's QA registry. (c) Face detect/embed with OpenCV YuNet + SFace (opencv already installed, Apache-2; avoids InsightFace licence). (d) Head yaw needs MediaPipe (new dependency, Apache-2) — face landmarks yaw vs pose shoulder yaw. (e) Clip <= ~10s at <= 1080p; target < 3s per call on the current box, else checks can be requested selectively. (f) Lip-sync (SyncNet) is out of scope.

## Plan

1. Write contract .coord/contracts/video-clip-analysis.md (owner video-processing-backend).
2. Request {video_url, window:{start,end}, reference_faces?:[base64], checks:[freeze,motion,flicker,cuts,faces,headYaw]}.
3. freeze: ffmpeg freezedetect over window + tail -> frozen spans. flicker: per-frame luma (signalstats) variance. cuts: ffmpeg scene score spikes inside window.
4. motion: OpenCV Farneback flow magnitude per second at low res.
5. faces: YuNet per sampled frame -> min face height ratio; SFace embedding cosine to reference faces and frame-to-frame drop.
6. headYaw: MediaPipe face landmarker yaw + pose shoulder yaw per frame -> max |delta|, max yaw jump.
7. Add mediapipe to requirements, model files in assets; pytest with fixture clips (frozen tail, head turn, identity swap).
8. Decision record for the MediaPipe dependency.

## Reason

Part of the QA revamp (JET-533). Decisions misses mid-clip morphs and head twists between sampled frames; these are deterministic and cheap with ffmpeg/OpenCV/MediaPipe.

## Related files

app/api/ (new route), app/processors/ (clip analysis), app/schemas/, requirements.txt, tests/, .coord/contracts/video-clip-analysis.md

## Acceptance criteria

Contract published; endpoint returns all six signals for a 8s 1080p clip in < 3s; fixtures: frozen tail detected, head-turn clip flags yaw delta > 100, identity-swap clip shows similarity drop; 401 without assertion, 422 on unknown field.

## Test steps

—

## Thread
2026-12-11T17:55:18+05:30 aquib N: created ticket, status: - -> open
2026-12-15T13:21:47+05:30 aquib N: Director v2 (artifact 'Director v2 plan', JET-542): please also cover a face match against a supplied reference image - input: clip + up to 3 reference face images per person; output per person: match score and the frames where it fails. Used to catch 'face does not match your photo' and identity drift across shots. Additive to the same POST /api/v1/clip-analysis.
