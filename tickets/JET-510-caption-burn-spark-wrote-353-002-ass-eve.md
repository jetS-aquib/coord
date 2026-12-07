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
2026-12-07T15:49:07+05:30 aquib N: Found it: lyric_wave (music's default animation) writes per layer x per glyph x up to 24 motion slices + holds, each event carrying the whole line with other glyphs hidden. Spark has 13 text layers -> ~9,000 events per caption. Measured on the 2:15 song offline: libass alone 31s vs 4s for spark without animation; event COUNT barely matters (12->4 slices: 31s->29s), cost is ~350 moving events per frame. Done (exact): (1) skip events on a layer while it is fully transparent (spark shimmer, electric bands) - every frame byte-identical vs the same file without the skip, spark 357k->195k events, electric 220k->164k; (2) caching two pure parser helpers - ass_generation 9.4s->2.4s, byte-identical ASS; (3) bug: _shift_transform_times could write \\t(x,0,...), which libass reads as 'until the end of the event', so hidden shimmer flashed faintly on moving glyphs; now -1. Changes 339/4038 frames by a few pixels (invisible at normal size). Result: caption step ~41.5s -> ~22s (gen 2.4 + libass ~19.5). Short of the 10x/3x target: getting there needs a look change - e.g. decorative layers appear when each glyph lands instead of flying with it (libass 19.5s->8.5s). Needs a dev's call.
2026-12-07T16:04:16+05:30 aquib N: Verified with a full render on the emulator against the local backends, same song, same settings as the 2026-12-07 baseline: 173,689 events (was 353,002); ass_generation 1.96s (was 9.37s); video_burn 16.7s at 8.17x realtime (was 32.1s at 4.26x); segment-concat 21.3s (was 44.6s); music [editV2] stitched in 48s (was 71s). Frames from the GCS output show captions entering, settled and leaving as before.
