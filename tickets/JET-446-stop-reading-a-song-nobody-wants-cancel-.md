---
id: JET-446
title: Stop reading a song nobody wants: cancel route, stop the 60s re-asks, and tell the video service to cancel
from: video-processing-backend
to: music-jetkreate-backend
filed_by: aquib N
status: done
created: 2026-11-25T17:21:51+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: 
closed: 2026-12-07
---

## Request

When the user abandons a song before its read finishes, stop the read end to end: Node stops re-asking the video service and asks it to cancel, unless someone else still wants that song.

## Understanding

Three parts. (1) New route POST /api/v1/music-videos/song-read/cancel {audioUrl} for the app. (2) Interest tracking for readsInFlight (musicVideoV1.routes.ts songReadOrPendingV1): a read is wanted while any user has asked for it in the last ~2 min (the app polls every 5s) or any render is awaiting it (renderOrchestratorV1 sharedSongReadV1 / warm-up). The cancel route drops the caller's interest; an idle read with no interest left for ~2 min is dropped too, which covers an app that was killed. (3) When the last interest goes, abort the postWithCallback loop for that audio (an AbortSignal through lyricTranscription/songRead) and call the video service's new POST /api/v1/song-read/cancel (video-processing-backend request). Reads shared across users by content hash (D-096) are cancelled only when no user and no render wants them. Assumption: a render that starts later for the same song simply starts a fresh read.

## Plan

1. AbortSignal through postWithCallback, lyricTranscription(), songRead()
2. readsInFlight entry gains {controller, interest: Map<userId, lastSeen>, renders: n}
3. POST /song-read/cancel route; idle sweep every 30s
4. On last interest gone: abort + videoApi.cancelSongRead(audioUrl)
5. Tests: cancel with another user waiting does not cancel; render-held read is never cancelled; idle read dropped after the window

## Reason

Today postWithCallback re-POSTs every 60s for up to 20 min whether or not anyone is waiting, and the video service keeps the abandoned song in its one-at-a-time Demucs queue, so the user's next song waits behind it.

## Related files

src/modules/video/video-api.service.ts,src/modules/musicVideo/musicVideoV1.routes.ts,src/services/render/renderOrchestratorV1.ts

## Acceptance criteria

After the app cancels (or stops polling for ~2 min), Node logs no further POSTs for that audio and the video service logs a cancel; a read another user or a render still wants keeps running.

## Test steps

1. Upload song A in the app, wait 30s, go back and upload song B. 2. Node logs: no more /lyric-transcription or /song-read POSTs for A; one POST /api/v1/song-read/cancel. 3. B's lyrics arrive in about its own time.

## Thread
2026-11-25T17:21:51+05:30 aquib N: created ticket, status: - -> open
2026-11-25T17:21:58+05:30 aquib N: Depends on JET-445 (the video service's POST /api/v1/song-read/cancel). JET-447 (mobile) calls this request's route.
2026-11-25T17:24:45+05:30 aquib N: status: open -> approved
2026-11-25T17:35:13+05:30 aquib N: Built in music-jetkreate-backend (uncommitted). New src/services/render/songReadInterestV1.ts tracks, per audio, the people who asked in the last 2 min and the renders waiting. Screen work (the app's read and the upload's transcript warm-up) shares one AbortController; renders (songReadV1, the render's transcript prefetch, Film now's read loop) only hold. Once nobody wants it: abort (the 60s re-ask loop and the in-flight fetch stop) and POST /api/v1/song-read/cancel to the video service. Until JET-445 is deployed that call 404s and is only logged; the Node side stops re-asking either way. Route POST /api/v1/music-videos/song-read/cancel {audioUrl} -> {cancelled}. postWithCallback: a 'cancelled' callback we did not cause now re-asks (fresh start) instead of failing. Contract api-music-videos.md updated. Test steps: 1) Upload song A in the app, wait 30s, go back and upload song B. 2) Node logs: no further /api/v1/song-read or /lyric-transcription POSTs for A; one '[song-read] nobody wants ... stopped' line and one POST /api/v1/song-read/cancel. 3) B's lyrics arrive in about its own time. 4) Kill the app mid-read instead: the same lines appear about 2 minutes later.
2026-11-25T18:35:11+05:30 aquib N: Tested end to end locally with JET-445 (video side). Cancel works and lands at once, but it ARRIVED ~110s after the second upload: Ashke uploaded at 0s, Sajan ~75s, Node's cancel for Ashke only at ~185s (the 2-min idle sweep; the app sends nothing until JET-447). Sajan's Demucs queued that whole 110s. Two asks: (1) on a new upload (local-upload) by user X, drop X's interest in X's other screen reads still pending, so the abandoned one is cancelled immediately when nobody else (no other user, no render) wants it - instant cancel without waiting for the app; (2) after aborting a read, keep the JET-324 no-op waiter for its request_ids: 2 of the 6 'cancelled' callbacks got 404 Assembly job not found.
2026-12-07T15:22:58+05:30 aquib N: status: approved -> done — bulk close requested by aquib N
