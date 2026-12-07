---
id: JET-490
title: Render planning reads the chosen model's limits: durations, start-only anchors, per-model seam threshold
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: done
created: 2026-12-01T12:29:08+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: D-113
closed: 2026-12-07
---

## Request

—

## Understanding

Study: ~/.claude/plans/pasted-content-id-1330-system-wide-distributed-hollerith.md. Phase 6b. Remove hardcoded 4/8s (cutPlanV1.ts:78/335, renderCostV1.ts:249), legacy 3-10s storyboard limits, the supportsEndFrame-only anchor gate (RO:2091); image model per tier/slot. Non-Google video stays behind your approval.

## Plan

1. Cut plan, storyboard, estimates read snapshot model limits.
2. Anchors for start-frame-only models; end pin optional.
3. seamThreshold from catalog providerOptions.
4. generateSceneImage gets the snapshot still model.

## Reason

—

## Related files

—

## Acceptance criteria

Changing omni's max to 10s in the catalog changes the cut plan of a new render and nothing in a running one; renders on Omni unchanged otherwise.

## Test steps

1. `npx vitest run src/services/models src/services/render`: all pass. `clipModelV1.test.ts` checks two things:
   - a catalog max of 10s changes a new render's cut and not a running one's
   - Omni as pinned equals the code's Omni
2. Render a song on today's catalog. The clip count, clip lengths and the call sheet's `seamThreshold` (9.0) are the same as before.
3. Save and make live a catalog where `omni` has `limits.maxDurationSec: 10` and `providerOptions.seamThreshold: 8`. A render started after that has clips up to 10s, and its call sheet shows `seamThreshold: 8`. A render already running keeps 8s clips and 9.0.
4. Create-and-render: the storyboard now asks for scenes of at most 8s (Omni's maximum) instead of the legacy 10s.

## Thread
2026-12-01T12:29:08+05:30 aquib N: created ticket, status: - -> open
2026-12-01T12:29:20+05:30 aquib N: linked decision D-113 (Each render pins its resolved model per step at start; clip and still models never change mid-render)
2026-12-01T15:32:16+05:30 aquib N: status: open -> approved
2026-12-01T15:40:10+05:30 aquib N: Built, not committed. Catalog rows gain limits {minDurationSec,maxDurationSec} and providerOptions.seamThreshold; the snapshot pins limits, capabilities and providerOptions. clipModelOfV1(plan) is the one read: cut plan, fallback packing, shot-length edits, anchors gate, clip calls, cost and seam threshold all use it. Anchors now go to any model that takes a start frame (was end-frame only); Omni is unchanged. A clip id only the catalog knows plays as Omni with its own apiModel and limits. Still model per tier/pick already came through the snapshot (JET-478/487). Not done: billing rate-card credits still price clips by the code's model (workCreditsV1), and the v0 storyboard keeps its legacy limits.
2026-12-01T15:40:10+05:30 aquib N: status: approved -> in_progress
2026-12-01T15:40:10+05:30 aquib N: status: in_progress -> review — Built, not committed; Test steps filled
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
