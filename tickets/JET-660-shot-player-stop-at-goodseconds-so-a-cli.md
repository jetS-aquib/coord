---
id: JET-660
title: Shot player: stop at goodSeconds, so a clip never ends on the reference photo
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: review
created: 2026-12-30T12:18:44+05:30
updated: 2026-12-30T13:02:14+05:30
decisions: 
---

## Request

When a person plays one shot's clip, stop (or loop) at the clip's goodSeconds when the poll sends it.

## Understanding

Some clips turn into the person's raw reference photo in their last moments. The final film already leaves that part out (JET-658), but opening a shot plays the whole file, so the photo shows. The poll now sends goodSeconds on such a clip only. Assumption: the file itself is not trimmed, so the player has to stop.

## Plan

1. Read the optional goodSeconds from each clip in the poll. 2. In the player of one shot, stop or loop there. 3. No field: play as today.

## Reason

The dev opened a clip while Heroine was filming and it ended on the raw photo.

## Related files

src/features/video/video-assets.tsx and the shot player

## Acceptance criteria

A clip with goodSeconds 5.75 never shows anything past 5.75 s. A clip without it plays to its end.

## Test steps

1. With JET-658 on the backend, open a film that is still being made and has a clip with `goodSeconds` in the poll (Heroine's shots 29 and 33 were such clips).
2. Tap that shot in the strip. It starts over just before `goodSeconds`; the reference photo never shows. Drag the bar past that point: it starts over.
3. Watch the reel at the top reach that shot. It moves on to the next shot at that point.
4. Tap a shot without `goodSeconds`. It plays to its end and loops, as before.

## Thread
2026-12-30T12:18:44+05:30 aquib N: created ticket, status: - -> open
2026-12-30T12:30:07+05:30 aquib N: status: open -> approved
2026-12-30T12:51:14+05:30 aquib N: Built in music-jetkreate-mobile, not committed. The tapped shot loops and the reel moves on 0.25 s before goodSeconds; video-assets.tsx needed nothing, it plays the finished film. expo-video cannot be given an end time, so this is watched from JS: a very slow device could still show a glimpse, and trimming the file on the server would be the full cure.
2026-12-30T13:02:14+05:30 aquib N: status: approved -> in_progress
2026-12-30T13:02:14+05:30 aquib N: status: in_progress -> review
