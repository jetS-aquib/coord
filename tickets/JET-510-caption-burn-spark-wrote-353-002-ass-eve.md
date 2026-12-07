---
id: JET-510
title: Caption burn: spark wrote 353,002 ASS events for a 2:15 song; cut the event count without changing the look
from: video-processing-backend
to: video-processing-backend
filed_by: aquib N
status: approved
created: 2026-12-07T15:21:30+05:30
updated: 2026-12-07T15:27:01+05:30
decisions: 
---

## Request

Make the caption step of segment-concat cheap. It is the slowest part of stitching today.

## Understanding

The cost is the number of ASS events, not x264. spark's own layer builder (_spark_typography_layers) emits ~20 events per caption line, so the 353k must come from somewhere else in _render_ass_impl or caption_kinetic (kinetic/lyric_wave builders, _ease steps, active-word overlays) multiplying per word or per time step. I have not found the source yet; step 1 is to find it. Assumes other styles may have the same problem and the fix must keep the rendered frames visually identical (or approved by the dev if not).

## Plan

1. Regenerate the spark ASS offline for this song's captions; count events by layer/builder to find the multiplier
2. Same count for every style in STYLES, to see which others are affected
3. Collapse the multiplier: merge per-step events into \\t transforms or fewer events, keep timings
4. Frame diff before/after at sample timestamps (same frames or approved)
5. Time ass_generation + video_burn before/after on the same song; add a CI test capping events per caption line

## Reason

Measured 2026-12-07 (2:15 song, 720x1280, spark style, M5): ass_generation 9.4s on one Python core, then the burn took 32.1s at 4.26x realtime using only ~2 cores because libass is parsing and rendering 353,002 events. That is 41.5s of the 72s stitch. On 4 vCPU x86 it is likely ~60s+. The video encode itself is a few seconds.

## Related files

app/processors/lyrics/caption_style_renderer.py,app/processors/lyrics/caption_kinetic.py,tests/

## Acceptance criteria

Same 2:15 song with spark: event count down by >=10x, ass_generation + video_burn at least 3x faster, sampled frames match the old output; other styles checked and listed

## Test steps

—

## Thread
2026-12-07T15:21:30+05:30 aquib N: created ticket, status: - -> open
2026-12-07T15:27:01+05:30 aquib N: status: open -> approved
