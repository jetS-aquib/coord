---
id: JET-490
title: Render planning reads the chosen model's limits: durations, start-only anchors, per-model seam threshold
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-01T12:29:08+05:30
updated: 2026-12-01T15:32:16+05:30
decisions: D-113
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

—

## Thread
2026-12-01T12:29:08+05:30 aquib N: created ticket, status: - -> open
2026-12-01T12:29:20+05:30 aquib N: linked decision D-113 (Each render pins its resolved model per step at start; clip and still models never change mid-render)
2026-12-01T15:32:16+05:30 aquib N: status: open -> approved
