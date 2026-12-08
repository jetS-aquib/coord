---
id: JET-528
title: Frozen frames before cuts: generate each clip ~1s longer than its slot so the model's held tail falls after the cut
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: in_progress
created: 2026-12-08T16:43:37+05:30
updated: 2026-12-08T16:49:00+05:30
decisions: 
---

## Request

Renders show the picture freezing for ~0.3-0.8s before many cuts (e.g. 0:18, 0:24 in mvr_1796726846785_429e66e8), across directors.

## Understanding

The freeze is in the provider's raw clips, not our stitch. Clips are already played from their start and trimmed to the musical length (cutPlanV1 applyTrimV1/out point), so asking for ~1s more than the slot pushes the held tail past the cut. Assumptions: the hold sits at the end of a take regardless of requested length (true across 5s and 7s clips measured); omni accepts up to 8s, so slots over 7s get whatever headroom is left; cost is ~$0.07 per clip (~15% more filming). Flag-gated so a flag-on vs flag-off render of the same song can be compared. Clips that would exceed maxDuration keep today's behaviour.

## Plan

1. cutPlanV1: generated length = min(max(ceil(musicalSeconds + headroom), min), max), headroom 1s, behind new flags.render.clipHeadroom (PostHog render-clip-headroom), default off.
2. Same formula in the trim/re-slot paths (applyTrimV1 generated(), orchestrator section re-length ~L1649) so every path agrees.
3. Make sure the out point is sent whenever generated > musical (cutPlanV1 L294) so the video service trims the tail.
4. Credit/cost estimate uses the musical length for the user and the generated length for our cost log; check nothing charges the user for headroom.
5. Unit test: with the flag on, every clip's durationSeconds >= musicalSeconds + 0.5 where the model allows it, and the out point is set.
6. Script: ffmpeg freezedetect over a render's clips at their played length, to measure before/after.

## Reason

gemini-omni ends many takes on a held frame: 13 of 37 clips in the 4 Kilo render freeze in their last 0.3-1.4s (5s clips from ~4.2-4.6s, 7s clips from ~5.4-6.3s), pinned or not. The cut plays each clip from 0 for musicalSeconds, and durationSeconds = ceil(musicalSeconds) leaves too little slack, so the frozen tail is on screen. Not the stitch, not shotCraft, and no QA looks for missing motion.

## Related files

src/services/render/cutPlanV1.ts,src/services/render/renderOrchestratorV1.ts,src/config/flags.ts,src/config/releaseCheck.test.ts

## Acceptance criteria

Same song rendered flag off vs on: freezedetect on the final finds the frozen-before-cut holds gone or down to <=2 (from 7); no clip plays past its musical length; filming cost up no more than ~20%.

## Test steps

—

## Thread
2026-12-08T16:43:37+05:30 aquib N: created ticket, status: - -> open
2026-12-08T16:44:21+05:30 aquib N: status: open -> approved
2026-12-08T16:49:00+05:30 aquib N: status: approved -> in_progress
2026-12-08T16:49:07+05:30 aquib N: Built (uncommitted). flags.render.clipHeadroom (PostHog render-clip-headroom, default off): generatedSecondsV1 in cutPlanV1 asks ceil(musical+1s) capped at the model max; used by the cut plan, trim/fold and a per-clip length change. Out point already trims to musical. Credits charged at ceil(musical), so the headroom is ours (renderCreditsV1). Baseline via scripts/rnd/freezeCheck.ts on mvr_1796726846785_429e66e8: 5/37 clips freeze on screen, 2.8s total. TEST STEPS — please paste into ticket:
1. Turn render-clip-headroom on for yourself in PostHog.
2. Render the same song (4 Kilo, standard). Its clip list shows 5s slots generated as 6s and 7s slots as 8s; the credit charge equals the flag-off render's.
3. npx ts-node --transpile-only scripts/rnd/freezeCheck.ts <new jobId> mvr_1796726846785_429e66e8 -> new render freezes on screen in fewer clips (target <=2) than the baseline's 5/37.
4. Watch the final around the old freeze points (0:18, 0:24): no hold before the cut.
Post-deploy: none (flag off by default).
