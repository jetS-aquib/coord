---
id: JET-597
title: Clip resolution per quality: Draft and Standard 720p, Best 1080p, set in the model catalog and priced at its own rate
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-23T12:59:46+05:30
updated: 2026-12-23T13:23:43+05:30
decisions: 
---

## Request

Bind clip resolution to quality on every clip model (Omni, Seedance, future ones), controlled in one place, with holds and charges at that resolution's rate. Also stop sending seed to Omni, which refuses it.

## Understanding

Best = hero. The quality decides the size on any model; a model that cannot film that large uses its largest. The person's Iris plan cap (maxTier) still limits it, never below 720p. A render already started keeps the size it was held at. Iris needs no change: it prices from the USD cost music sends.

## Plan

1. policy.resolutions (per quality), limits.maxResolution (per model) and pricing.perSecondByResolution in the model catalog, code defaults when absent. 2. Pin the size on the render; both adapters send it. 3. Quote, hold, usage log and settle use that size's rate, also on a rate card with only 720p rows. 4. Contracts once approved: /estimate tiers gain resolution (additive), api-admin gets the three catalog fields.

## Reason

Asked by the dev on 2026-12-23. Best had no resolution difference, and 1080p on the old code would have been charged at 720p.

## Related files

videoModelsV1, catalogSeedV1, modelResolverV1, configBundlesV1, clip adapters, billing, renderCostV1

## Acceptance criteria

Best films at 1080p and is quoted, held and charged at the 1080p rate; Draft and Standard are unchanged; changing the catalog changes new renders only.

## Test steps

—

## Thread
2026-12-23T12:59:46+05:30 aquib N: created ticket, status: - -> open
2026-12-23T13:22:57+05:30 aquib N: Added since: filmedOn { model, label, resolution } | null on the render status and on video in the detail read (additive). It goes into api-music-videos.md with the other contract changes once this is approved.
2026-12-23T13:23:43+05:30 aquib N: status: open -> approved
