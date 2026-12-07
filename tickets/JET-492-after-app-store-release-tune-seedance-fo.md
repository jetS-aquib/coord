---
id: JET-492
title: [After App Store release] Tune Seedance for v1: pinning prompt, seam threshold, catalog and rate card
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: done
created: 2026-12-01T17:20:28+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: D-116, D-120
closed: 2026-12-07
---

## Request

Make Seedance clips match their stills and set its quality thresholds, then offer it in the catalog. After JET-491. Deprioritised until after the App Store release.

## Understanding

Needs paid R&D renders, roughly 2-3 songs plus probes, in the style of scripts/rnd/omni12.ts. Seedance is start-frame only, so cuts between clips are not pinned at both ends and seams will score higher than Omni's; the threshold has to come from measurement, not a guess. Assumes it stays admin-only (a tier or a catalog default) until measured; user choice via Advanced comes after.

## Plan

1. R&D script: the same shots on Omni and Seedance, measuring start-frame lock and seam scores.
2. Pick the pinning wording for Seedance; put it in providerOptions if it differs per model.
3. Set providerOptions.seamThreshold for each Seedance row from the measurements.
4. Catalog: Seedance rows active and allowed for render.clip, optionally a tier; billing rate-card entry per model.
5. Record the threshold choice as a decision.

## Reason

The start-pin instruction and the 9.0 seam threshold were measured on Omni. Unmeasured, Seedance either re-renders too much (cost) or lets bad cuts through.

## Related files

scripts/rnd/, src/services/ai/omniVideoService.ts, catalog (admin console), billing rate card

## Acceptance criteria

A full render on Seedance completes with re-renders within budget. Its seam threshold is recorded with the measurements behind it. A user (Advanced, once allowed) or a tier can pick it, and the estimate prices it at Seedance's rate.

## Test steps

1. On the server you test against, check BYTEPLUS_API_KEY is set (the seed catalog will not publish without it).
2. With `advanced-models` on and `model-seedance-2-5` off for your user, GET /api/v1/models: the clip slot lists "Seedance 2.5" with badge beta, available false, reason rollout. Omni is still the default.
3. Turn `model-seedance-2-5` on for your user only. Pick Seedance 2.5 as the clip model in Advanced and render a short song. Its clips open on their stills, there are no closing stills, and the admin render detail shows render.clip = seedance-2-5.
4. Render the same song as another user without the flag: it films on Omni, as before.

## Thread
2026-12-01T17:20:28+05:30 aquib N: created ticket, status: - -> open
2026-12-01T17:20:35+05:30 aquib N: linked decision D-116 (Seedance (BytePlus) clips onboarded after the App Store release, as a backend-only deploy)
2026-12-02T14:54:02+05:30 aquib N: status: open -> approved
2026-12-02T15:02:25+05:30 aquib N: status: approved -> in_progress
2026-12-02T15:02:25+05:30 aquib N: Code half done, measurement not run. Catalog providerOptions.pinStartInstruction (per-model start-pin wording, pinned with the render) next to seamThreshold. scripts/rnd/seedance.ts: A (free, run) re-cuts songs for Omni vs Seedance 1.5 Pro: 15 vs 23 clips and $7.18 vs $10.22 video on GmjHindi-Song3; 30 vs 34, $12.32 vs $15.40 on Heroine; 19 vs 23, $8.06 vs $11.13 on the lofi track. B (--probe N, PAID, about $0.62 per shot) compares Omni's wording with a candidate on real stills and scores the opening lock. Left: run B (needs a go on spend), pick wording + threshold, publish the catalog (pinStartInstruction, seamThreshold, allowed/tier) and add Seedance rate-card entries; record the threshold as a decision.
2026-12-02T15:09:47+05:30 aquib N: 2026-12-02: Seedance 1.5 Pro's endpoint is closed on our BytePlus account (InvalidEndpoint.ClosedEndpoint on all 8 probe submissions; nothing charged). Decision from the dev: keep only Seedance 2.5 in the v1 registry; 1.5 Pro removed from videoModelsV1, the tests and scripts/rnd/seedance.ts (default --model is now seedance-2-5). Seedance is onboarded (catalog publish + rate card) only after tuning. Tuning = the paid probe on 2.5 at $0.231/s, about $2.77 per shot pair; not run yet, needs a go with a budget. Note 2.5 costs ~3.3x Omni per second.
2026-12-02T15:24:52+05:30 aquib N: 2026-12-02 probe on seedance-2-5 (--probe 2, 4 clips of 6s, ~$5.50 at $0.231/s), shots 0-1 of mvr_1796120668217_21e710ad, 16:9. Opening score (still vs first frame, lower = closer; Omni 2.6-3.3): Omni's pin wording 2.42 / 2.36, candidate wording 2.64 / 2.35. All 4 open on their still; the wording makes no measurable difference, so no pinStartInstruction is needed. No bad opening was seen, so the data gives no split for a threshold: keep Omni's 9.0. Speed: BytePlus took 138-300 s per 6 s clip (23-50 s per output second), vs 9.3 in the registry and 5.3 for Omni. That is the real cost of this model for a 20-30 clip song, together with its price (3.3x Omni).
2026-12-02T15:41:10+05:30 aquib N: linked decision D-120 (Seedance 2.5 onboarded as a preview clip model; 1.5 Pro dropped)
2026-12-02T15:41:40+05:30 aquib N: status: in_progress -> review
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
