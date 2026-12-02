---
id: JET-492
title: [After App Store release] Tune Seedance for v1: pinning prompt, seam threshold, catalog and rate card
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-01T17:20:28+05:30
updated: 2026-12-02T14:54:02+05:30
decisions: D-116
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

—

## Thread
2026-12-01T17:20:28+05:30 aquib N: created ticket, status: - -> open
2026-12-01T17:20:35+05:30 aquib N: linked decision D-116 (Seedance (BytePlus) clips onboarded after the App Store release, as a backend-only deploy)
2026-12-02T14:54:02+05:30 aquib N: status: open -> approved
