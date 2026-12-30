---
id: JET-670
title: Trimmed clips come out up to a frame long, so every cut lands later than the last and lips drift from the song
from: music-jetkreate-backend
to: video-processing-backend
filed_by: aquib N
status: approved
created: 2026-12-30T18:42:06+05:30
updated: 2026-12-30T19:37:02+05:30
decisions: 
---

## Request

When a clip is trimmed for a stitch, return exactly round(length x 30) frames at 30 fps, never a frame more.

## Understanding

clip_trim.py cuts with -t at the clip's own 24 fps, which rounds the length UP to a whole 24 fps frame. The xfade chain's fps=30 then rounds UP again. Those two steps predict 129, 198, 198, 99, 198 and 198 frames for the first six shots, and the film has exactly those. Nothing takes the extra back, so it adds up. Assumption: every stitch output is 30 fps (target_fps=30). Not checked: whether the v1 stitch and clips that are never trimmed drift as well. A stitch is also built in separate segments, so the service cannot know where a clip sits in the film; the backend has to send lengths that already sit on the 30 fps grid.

## Plan

1. Video service: in trim_clip, resample to 30 fps in the same encode and cap the output at round(length x 30) frames.
2. Video service: test with 24 fps clips and odd lengths (4.269, 6.574, 3.287): the frame count is exact, and ten clips joined end within one frame of the planned total.
3. Music backend (ours, separate commit): place each cut on the nearest 1/30 s of the whole film, so the remaining rounding never adds up.

## Reason

Measured on the first Seedance singing film (mvr_1798634850614_0631f654, 7 shots, 37 s). The song is in place to the millisecond, but the cuts land 31, 57, 84, 97, 123 and 149 ms late: about 25 ms more per shot. The two singing shots are 0 ms late as delivered by Seedance and measured 80 and 120 ms late in the finished film; our limit is 80 ms. A 40-shot song would end about a second out. It moves the cuts off the beat in films without lip sync too.

## Related files

app/services/clip_trim.py, app/processors/ffmpeg/builders/video_filter_builder.py

## Acceptance criteria

Re-stitching mvr_1798634850614_0631f654 puts every cut within one 30 fps frame (34 ms) of its planned time, and both singing shots score within 80 ms.

## Test steps

1. Restart the video service on this branch.
2. Stitch mvr_1798634850614_0631f654 again. The music backend keeps finished segments and reuses one when the request is the same (JET-603, stitchInSegmentsV1), so make sure it builds new ones, or the old late cuts come back.
3. Count the frames of the first six shots: 128, 197, 197, 99, 197, 197 (they were 129, 198, 198, 99, 198, 198).
4. Measure the cuts: each within 34 ms of its planned time. Score the two singing shots: each within 80 ms.

## Thread
2026-12-30T18:42:06+05:30 aquib N: created ticket, status: - -> open
2026-12-30T19:37:02+05:30 aquib N: status: open -> approved
2026-12-30T19:40:48+05:30 aquib N: Built in video-processing-backend, not committed. trim_clip now gives exactly round(length x 30) frames; ten joined clips were 8 frames too long before, 0 now (hard cuts). video_filter_builder.py needed no change. For the music backend: step 3 is still to do there, and kept segments (JET-603) are keyed on the request only, so an unchanged request returns the old late segment.
2026-12-31T00:11:50+05:30 aquib N: Video service part committed as c78af60 on feat/batch-6-lyrics, not pushed. Step 3 (music backend) is still to do.
2026-12-31T00:16:35+05:30 aquib N: Music backend part (step 3) built, not committed: assembly/frameGridV1.ts puts every cut on the nearest 1/30 s of the whole film, and kept segments from before are not reused. Checked on the seven real Hindi clips with trim_clip: 128, 197, 197, 99, 197, 198, 103 frames, every cut within 16 ms of plan (149 ms late before). Shot 6 is 198, not the 197 in the test steps, because it takes back the rounding of the five before it. Not yet seen in a full stitched film.
2026-12-31T01:42:46+05:30 aquib N: Seen in a full stitched film (mvr_1798660498951_47cc48ae, 7 shots, 37.6 s): every cut within 17 ms of plan, sound at 0 ms, against up to 149 ms late before.
