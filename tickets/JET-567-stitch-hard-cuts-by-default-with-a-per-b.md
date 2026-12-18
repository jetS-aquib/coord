---
id: JET-567
title: Stitch: hard cuts by default with a per-boundary transition hint, and an optional finishing pass (grade, grain)
from: music-jetkreate-backend
to: video-processing-backend
filed_by: aquib N
status: open
created: 2026-12-18T02:50:16+05:30
updated: 2026-12-18T02:50:16+05:30
decisions: 
---

## Request

Let the backend say per boundary whether it is a hard cut or a crossfade, default to hard cuts, and offer an optional finishing pass (colour grade from a palette, fine grain) on segment-stitch. All additive.

## Understanding

Additive only: optional transitions[] (one per boundary: 'cut' | 'fade') and optional finish {grade?: palette or LUT name, grain?: 0-1} on segment-stitch and segment-concat. Absent = exactly today's output, so mobile and older backends are unaffected. Default for NEW requests from the music backend will be cut; the service default itself does not change. Assumes ffmpeg-only (no new dependency).

## Plan

1. Schema: optional transitions[] and finish on the two stitch endpoints; contract updated.
2. transition_selector honours a per-boundary hint; no hint = current behaviour.
3. Finishing pass as one ffmpeg filter chain (curves/LUT, noise), applied after captions, before audio mux.
4. Tests: a request without the new fields is byte-identical to today; a 'cut' boundary has no blended frames.

## Reason

Our cuts read soft because every boundary gets a 0.2 s crossfade (docs/rnd/00-architecture.md). Singing shots need frame-exact hard cuts or the sync slips. The finishing pass is the cheapest way to stop clips looking like raw AI output.

## Related files

app/schemas (stitch), app/services/transition_selector.py, ffmpeg_engine.py, .coord/contracts/video-segments.md

## Acceptance criteria

Old requests unchanged; a render with transitions all 'cut' has no blended frames at any boundary; finish adds grade and grain visibly.

## Test steps

—

## Thread
2026-12-18T02:50:16+05:30 aquib N: created ticket, status: - -> open
2026-12-18T13:00:45+05:30 aquib N: Not needed, found 2026-12-18: hard cuts already ship (EDIT_V2 stitches with cut_style 'hard', JET-344/345), and the finishing pass already exists (JET-362 'film' finish: grade, grain, halation on segment-concat) behind backend flag filmFinish=false. Turning that flag on is a quality change, so it goes with soul (JET-569), no video-service work. Suggest dropping this request.
