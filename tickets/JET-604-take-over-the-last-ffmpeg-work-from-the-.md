---
id: JET-604
title: Take over the last ffmpeg work from the music backend: voice slices, black-screen vocal video, brightness, panel crop
from: music-jetkreate-backend
to: video-processing-backend
filed_by: aquib N
status: review
created: 2026-12-25T02:52:15+05:30
updated: 2026-12-27T19:51:16+05:30
decisions: D-158
---

## Request

Offer the media steps the music backend still does with its own ffmpeg, so it can remove ffmpeg.

## Understanding

New endpoints or optional fields only; nothing existing changes. The film pipeline needs: (a) a slice of a vocal stem, with the time ranges the caller lists silenced, as audio or as a black-screen video with that sound, which Seedance lip sync needs (the caller lists other singers and backing, but some echoes are worth lip-syncing and stay in, so this service never decides that itself); (b) average brightness of clips; (c) cropping a still to its largest panel; (d) laying an audio slice over a clip for checking. Single frames and lists of frames already exist in /frame-extraction. Older shared code also joins sound to video, reads durations and converts WAV to MP3; list these, and add only what a live caller still needs. The mouth-timing score stays in JET-566, not here. Long jobs answer 202 like the other endpoints. Splitting lead from backing, fitting supplied lyrics to the song and reporting what lyric reading costs are separate requests, not here. Code rules (dev's, 2026-12-26): simple code; a file opens with two or three lines saying what it does and why; a short JSDoc on each shared function; long history moves out of headers into requests; aim for under 400 lines a file; code sits in the folder of its layer; a split is its own commit that only moves code. In Python the same rule applies with docstrings, one service file per media step.

## Plan

1. Agree the shapes in a new contract, video-media-tools.md.
2. Voice slice endpoint: start, length, silenced ranges, output audio or black-screen video.
3. Optional brightness on the existing video-analysis endpoint, or a light one if that is too slow per clip.
4. Panel crop for images.
5. Sound over clip, stream copy where possible.
6. Tests on length accuracy and on silence in the silenced ranges.
7. Short fades at each silenced edge, so a cut echo leaves no click.

## Reason

Dev decision: all ffmpeg work lives in video-processing-backend.

## Related files

app/api/v1/routes, app/services, .coord/contracts/video-media-tools.md

## Acceptance criteria

A 7 s slice is within 20 ms of the asked length; silenced ranges are silent; the black-screen video plays with the right sound; existing endpoints answer exactly as before. A range the caller did not list is untouched.

## Test steps

1. In video-processing-backend, on `feat/jet-604-media-tools`, run `.venv/bin/python -m pytest tests/test_media_tools.py -q`. Expect 27 passed. They use real ffmpeg on made-up files; only downloads and the bucket are faked.
2. After a deploy, call `POST /api/v1/audio-slice` through the music backend's signed client with a song's `vocals_url`, `startSeconds` 60, `seconds` 7 and one `silence` range. Open the answered `url`: 7 seconds, silent only in that range, no click at its edges.
3. The same with `"output": "blackVideo"`: a black 1280x720 video playing the same sound.
4. `POST /api/v1/media-measure` with a dark clip and a normal one, `"brightness": true`: the dark one is near 16, the normal one well above.
5. `POST /api/v1/panel-crop` with a still that came back as a grid: its panels, largest first. With a normal still: `[]`.
6. `POST /api/v1/sound-over-clip` with a clip and the slice from step 2: the clip plays the slice instead of its own sound.

## Thread
2026-12-25T02:52:15+05:30 aquib N: created ticket, status: - -> open
2026-12-25T02:53:04+05:30 aquib N: linked decision D-158 (All ffmpeg work lives in video-processing-backend; the music backend runs none)
2026-12-26T15:02:40+05:30 aquib N: Revised 2026-12-26 after the dev's feedback on the plan, before approval: the caller chooses what is silenced, so echoes worth lip-syncing stay in.
2026-12-27T19:38:16+05:30 aquib N: status: open -> approved
2026-12-27T19:48:13+05:30 aquib N: status: approved -> in_progress
2026-12-27T19:51:16+05:30 aquib N: status: in_progress -> review
2026-12-27T19:52:49+05:30 aquib N: Committed a16476b on feat/jet-604-media-tools, on top of JET-617. Not pushed or deployed.
