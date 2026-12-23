---
id: JET-597
title: Clip resolution per quality: Draft and Standard 720p, Best 1080p, set in the model catalog and priced at its own rate
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-23T12:59:46+05:30
updated: 2026-12-23T13:25:23+05:30
decisions: D-155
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

1. Iris, new video, Ready step: Best costs more than before; Draft and Standard cost the same.
2. Film a 10 second Best video on Omni. The downloaded file is 1080x1920 (tall) or 1920x1080 (wide), and the final charge is not more than the hold.
3. Film a Draft: the file is 720p.
4. Admin > System > Models: set Max resolution 720p on seedance-2-5, save, make it live. Back in Iris, Best with Seedance drops in price within about 10 seconds. (Making it live asks you to sign in again.)
5. Open a finished video with the network tab open: `video.filmedOn` in the detail response names the model and size; an older video says 720p.

Checked locally on 2026-12-23: steps 1, 2 and 4 in the browser (held 561, charged 167, returned 394; Seedance Best 1,511 -> 667 credits); step 5 by unit test and by reading all 189 local renders, not in the browser. Not run: step 3, and any Seedance clip at 1080p.

## Thread
2026-12-23T12:59:46+05:30 aquib N: created ticket, status: - -> open
2026-12-23T13:22:57+05:30 aquib N: Added since: filmedOn { model, label, resolution } | null on the render status and on video in the detail read (additive). It goes into api-music-videos.md with the other contract changes once this is approved.
2026-12-23T13:23:43+05:30 aquib N: status: open -> approved
2026-12-23T13:25:05+05:30 aquib N: status: approved -> in_progress
2026-12-23T13:25:23+05:30 aquib N: linked decision D-155 (Clip resolution is set per quality in the model catalog and priced at its own rate)
2026-12-23T13:25:23+05:30 aquib N: status: in_progress -> review
