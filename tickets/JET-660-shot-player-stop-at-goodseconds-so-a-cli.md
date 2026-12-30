---
id: JET-660
title: Shot player: stop at goodSeconds, so a clip never ends on the reference photo
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: approved
created: 2026-12-30T12:18:44+05:30
updated: 2026-12-30T12:30:07+05:30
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

—

## Thread
2026-12-30T12:18:44+05:30 aquib N: created ticket, status: - -> open
2026-12-30T12:30:07+05:30 aquib N: status: open -> approved
