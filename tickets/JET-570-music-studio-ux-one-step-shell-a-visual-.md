---
id: JET-570
title: Music studio UX: one step shell, a visual call-sheet timeline, live dailies, plain errors
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: open
created: 2026-12-18T02:50:47+05:30
updated: 2026-12-18T02:50:47+05:30
decisions: 
---

## Request

Make the music studio feel like a modern product, not another AI tool, while keeping the upload-and-Continue flow stakeholders like.

## Understanding

Same steps (Song, Lyrics, Director, Direction, Ready, Working, Call sheet, Video) and same backend calls; this is UI only, no backend change. Keep Tailwind 4; replace ms-* classes with tokens. Start with an impeccable audit of the studio and work from its findings. The Lip sync toggle stays hidden (JET-565) until JET-568's lip sync v2 passes.

## Plan

1. impeccable audit of components/music-studio; agree the findings.
2. Split music-studio.tsx into one component per step + a StepShell (header, sticky progress rail, one Continue in a fixed place).
3. Call sheet as a timeline: waveform with section bands, a who-sings lane per singer, shot thumbnail strip, click for details.
4. Working: stills and clips land in the timeline as they finish, honest ETA, no bare spinner.
5. Error copy mapped from backend causes.
6. Design tokens, restrained step motion, dark cinematic surface, real thumbnails wherever text describes an image.

## Reason

music-studio.tsx is one 1,367-line component with ad-hoc ms-* classes; the call sheet is lists; waits are spinners; backend 400 text is shown raw.

## Related files

apps/iris/components/music-studio/*, apps/iris/app/(tools)/music-video/page.tsx, music-studio.css

## Acceptance criteria

Upload to finished video in Iris on desktop and mobile widths with only Continue presses; every step has the same shell; the call sheet shows the timeline; no raw backend errors.

## Test steps

—

## Thread
2026-12-18T02:50:47+05:30 aquib N: created ticket, status: - -> open
