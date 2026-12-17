---
id: JET-557
title: Prompts per provider: one shot intent, Omni/Seedance/Nano Banana builders, remove prompt conflicts
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-17T12:04:19+05:30
updated: 2026-12-17T12:05:32+05:30
decisions: 
---

## Request

Tune prompts per provider from official docs and practitioner research, and remove the steps in our pipeline that contradict or override each other, so Omni output is client-presentable.

## Understanding

Plan approved by the user 2026-12-17 (~/.claude/plans/precious-splashing-dewdrop.md). Clients own their artists' faces. Omni decides how to use a single image unless told (task field); takes up to 6 face references; defaults to multiple shots; wants short motion-only text with a start image. Nano Banana wants labelled references by role and positive phrasing; end frames should be edits of the start frame. Seedance wants an index-bound timeline prompt and refuses real faces unless authorized. Assumption: probes (spend approved, ~Rs 1,500-2,500) run first using the face photos already uploaded in earlier test renders, and decide the identity route.

## Plan

1. Probes on live APIs (Omni task field, refs+frames, recognizable-face block; Seedance face first_frame, ref mode; NB2 vs NB3).
2. ShotIntentV1 + omniClipPromptV1, seedanceClipPromptV1, stillPromptV1 in promptBuildersV1.ts, tagged by skill.
3. Conflict fixes: closing still as true edit, locked camera on pinned clips, no identity paragraphs or off-screen people in clip text, positive phrasing, fallback paths rebuilt from frames sent, pin-aware QA correction, place-only plate brief, generateSceneImage modes, no quoted lyrics or real names, sanitize small-diff only.
4. Identity route per provider from the probes.
5. Golden-set old vs new.

## Reason

A fresh local render after Director v3 still could not be shown to a client; research found 16 internal prompt conflicts and that our prompts break each provider's documented rules.

## Related files

src/services/render/promptBuildersV1.ts, renderOrchestratorV1.ts, renderPromptsV1.ts, cinematographyV1.ts, frameGateV1.ts, clipCheckV1.ts, promptSafetyV1.ts, src/services/ai/omniVideoService.ts, src/services/ai/thumbnails.ts, scripts/rnd/

## Acceptance criteria

Builder unit tests with word caps; no identity paragraphs/negative-priming strings in prompts; probe table on the request; fresh render with real face photos compared to mvr_1797428425829_6192a21f. Must not break the TestFlight mobile build: API additive only.

## Test steps

—

## Thread
2026-12-17T12:04:19+05:30 aquib N: created ticket, status: - -> open
2026-12-17T12:05:32+05:30 aquib N: status: open -> approved
