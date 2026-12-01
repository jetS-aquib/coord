---
id: JET-478
title: Model resolver over today's constants: step registry, catalog seed, per-step model snapshot on render plans
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-01T12:28:52+05:30
updated: 2026-12-01T12:39:45+05:30
decisions: D-112, D-113
---

## Request

—

## Understanding

Study: ~/.claude/plans/pasted-content-id-1330-system-wide-distributed-hollerith.md. Phase 1. Give every AI call a step id and resolve its model through one function, still returning exactly today's models. Assumes the v1 render is the priority and legacy /api/ai flows join via 'assistant.*' steps. Depends on JET-477.

## Plan

1. src/services/models/stepsV1.ts: step ids + kind + required capabilities.
2. catalogSeedV1.ts generated from aiModels.ts, videoModelsV1.ts, MODEL_PRICING.
3. modelResolverV1.ts: snapshot -> user slot -> tier -> step default -> fallback, with reason.
4. Pass stepId at every v1 call site (text, vision, generateSceneImage, generateClipV1).
5. startRenderV1 writes plan.modelSnapshot (+ numeric flags, buildSha) into aiContext; old plans get one lazily from legacy constants.
6. Golden test: every step x tier resolves to the model used before. Kill flag flags.models.resolver.

## Reason

—

## Related files

—

## Acceptance criteria

Golden test green; a fresh render's plan has modelSnapshot naming every step; a render resumed after a deploy keeps its snapshot; no model or cost changes vs before.

## Test steps

—

## Thread
2026-12-01T12:28:52+05:30 aquib N: created ticket, status: - -> open
2026-12-01T12:29:20+05:30 aquib N: linked decision D-112 (Models are published data checked against steps and adapters in code; no gateway service)
2026-12-01T12:29:20+05:30 aquib N: linked decision D-113 (Each render pins its resolved model per step at start; clip and still models never change mid-render)
2026-12-01T12:39:45+05:30 aquib N: status: open -> approved
