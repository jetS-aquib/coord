---
id: JET-604
title: Take over the last ffmpeg work from the music backend: voice slices, black-screen vocal video, brightness, panel crop
from: music-jetkreate-backend
to: video-processing-backend
filed_by: aquib N
status: open
created: 2026-12-25T02:52:15+05:30
updated: 2026-12-25T02:53:04+05:30
decisions: D-158
---

## Request

Offer the media steps the music backend still does with its own ffmpeg, so it can remove ffmpeg.

## Understanding

New endpoints or optional fields only; nothing existing changes. The film pipeline needs: (a) a slice of a vocal stem, with chosen time ranges silenced (other singers, echoes, backing), as audio or as a black-screen video with that sound, which Seedance lip sync needs; (b) average brightness of clips; (c) cropping a still to its largest panel; (d) laying an audio slice over a clip for checking. Single frames and lists of frames already exist in /frame-extraction. Older shared code also joins sound to video, reads durations and converts WAV to MP3; list these, and add only what a live caller still needs. The mouth-timing score stays in JET-566, not here. Long jobs answer 202 like the other endpoints.

## Plan

1. Agree the shapes in a new contract, video-media-tools.md.
2. Voice slice endpoint: start, length, silenced ranges, output audio or black-screen video.
3. Optional brightness on the existing video-analysis endpoint, or a light one if that is too slow per clip.
4. Panel crop for images.
5. Sound over clip, stream copy where possible.
6. Tests on length accuracy and on silence in the silenced ranges.

## Reason

Dev decision: all ffmpeg work lives in video-processing-backend.

## Related files

app/api/v1/routes, app/services, .coord/contracts/video-media-tools.md

## Acceptance criteria

A 7 s slice is within 20 ms of the asked length; silenced ranges are silent; the black-screen video plays with the right sound; existing endpoints answer exactly as before.

## Test steps

—

## Thread
2026-12-25T02:52:15+05:30 aquib N: created ticket, status: - -> open
2026-12-25T02:53:04+05:30 aquib N: linked decision D-158 (All ffmpeg work lives in video-processing-backend; the music backend runs none)
