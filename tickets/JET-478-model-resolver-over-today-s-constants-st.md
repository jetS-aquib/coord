---
id: JET-478
title: Model resolver over today's constants: step registry, catalog seed, per-step model snapshot on render plans
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: done
created: 2026-12-01T12:28:52+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: D-112, D-113
closed: 2026-12-07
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

1. `npx vitest run src/services/models`: all pass. The golden test checks every step × tier against the old constants.
2. Start a render on staging. Its RenderPlanV1 document has `modelSnapshot` with all 15 steps (`render.clip` is `omni`, the text steps are `gemini-3.5-flash`, `render.still` is `gemini-3.1-flash-lite-image`), plus `catalogVersion: 0` and `buildSha`.
3. Resume a render that started before this deploy. It gets a `modelSnapshot` on resume and finishes on the same models.
4. Compare the cost and the models in GenerationLog for that render with a render of the same song from before. Nothing changes.
5. Kill switch: set `flags.models.resolver = false` and render again. Same models.

## Thread
2026-12-01T12:28:52+05:30 aquib N: created ticket, status: - -> open
2026-12-01T12:29:20+05:30 aquib N: linked decision D-112 (Models are published data checked against steps and adapters in code; no gateway service)
2026-12-01T12:29:20+05:30 aquib N: linked decision D-113 (Each render pins its resolved model per step at start; clip and still models never change mid-render)
2026-12-01T12:39:45+05:30 aquib N: status: open -> approved
2026-12-01T12:50:17+05:30 aquib N: Built. New src/services/models/{stepsV1,catalogSeedV1,modelResolverV1}.ts. The catalog is derived from aiModels.ts, videoModelsV1.ts and MODEL_PRICING (version 0), not copied. Resolution order: snapshot > request modelKey (admins, JET-477) > tier, or the project model when there is no tier > step default. Each candidate is checked against the step's allowed list. startRenderV1 pins modelSnapshot (every step, buildSha, non-boolean flags.render values) and sets it in aiContext; runPlanV1 backfills old plans once. Call sites switched: the 9 render text steps, the frame gate and clip QA, storyboard, cast, generateSceneImage (when no model is named) and the clip (via plan.modelKey). Kill switch: flags.models.resolver. BUILD_INFO moved to src/shared/buildInfo.ts. Not done: legacy /api/ai flows (assistant.* steps) stay on the old resolvers; they move in JET-480/481.
2026-12-01T12:50:17+05:30 aquib N: status: approved -> in_progress
2026-12-01T12:50:18+05:30 aquib N: status: in_progress -> review — built; see the BUILT note and Test steps
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
