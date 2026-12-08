---
id: JET-526
title: Move still and clip QA from flash to the Gemini Decisions API behind a flag (shadow first), plus a free scene-jump check inside clips
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-08T13:32:44+05:30
updated: 2026-12-08T13:35:34+05:30
decisions: D-126, D-127
---

## Request

Switch the still check (checkFrameV1) and clip QA (checkClipV1) from gemini-3-flash-preview to gemini-decision-1, behind a per-check flag with a shadow mode, and add a deterministic in-clip scene-jump check for what both models miss.

## Understanding

Same questions, same failure rules (gateFailuresV1, worthRedrawingV1, worthRerenderingV1); only the reader changes. Decisions answers are mapped into the existing FrameReadingV1 as in scripts/rnd/decisionsQa.ts, using the per-question true/false criteria that came out of the spike. Assumptions: (1) a raw fetch to v1beta/decisions is acceptable, so @google/genai stays at 2.17 (the SDK needs >=3.2; bumping it is its own change); (2) the yes cut-off stays 0.5, since 0.3 flooded false redraws; (3) hero's strict mode (two reads, keep agreed) becomes one Decisions read, since it gives probabilities and not samples — I'm guessing at this, and shadow mode will show whether hero needs more; (4) shadow means flash still decides and Decisions is logged beside it, on for the first renders until a person compares the disagreements, then flip; (5) a generated clip should contain no cut, so any ffmpeg scdet cut inside the shipped range is a defect; its threshold is measured on the labelled clips (b02f6925#c9, 40be4d85#c0 broken; the 10 fine ones), not guessed. Out of scope: the hero take pick (untested, no hero renders yet), the correction rewrite (stays on the text model), a question for hands grabbing at air.

## Plan

1. src/services/models/decisionsV1.ts: one raw-fetch call through the existing call gate (lane, timeout, 429 back-off), token logging to GenerationLog, MODEL_PRICING entry $0.10/M in, $0 out.
2. Move asksOfV1 / decisionQuestionsV1 / readingOfV1 / DECISION_CRITERIA_V1 from the spike into src (frameGateV1 or a new decisionReadV1.ts), with unit tests replacing the selftest.
3. readFramesV1 gets a Decisions path; flags.render.decisionsQa = { still: 'off'|'shadow'|'on', clip: same }, default 'shadow'.
4. Shadow: run both, act on flash, log both verdicts plus disagreements (PostHog eval event, and on the anchor and clip records) for comparison.
5. Hero strict: one Decisions read when on.
6. Scene-jump check: ffmpeg scdet over the shipped range in the clip check; a cut fails as a new kind 'jump', acted on like reversal and identity; threshold from the labelled clips; fails soft to no verdict.
7. Spike script: import from src instead of its own copies.
8. Tests, typecheck, one standard render in shadow, compare.

## Reason

JET-525: on 13 clips that flash had failed for a re-render and a person then labelled, Decisions was right on 11 and flash on 3; flash false-alarmed on all 10 fine clips. Each false alarm can buy a re-render (about $0.66 per 8s standard clip). Per check, Decisions is 6-20x cheaper ($0.0005 vs $0.011 per clip) and about 4x faster (3s vs 14s). On 60 stills: 95% same redraw decision as stored vs flash 88%. Both models missed mid-clip jumps (a cut to another place, a one-frame teleport).

## Related files

src/services/models/decisionsV1.ts, src/services/render/frameGateV1.ts, src/services/render/clipCheckV1.ts, src/services/render/clipQaV1.ts, src/config/flags.ts, src/utils/tokenLogger.ts, scripts/rnd/decisionsQa.ts

## Acceptance criteria

With still/clip = 'shadow', a standard render behaves as today and records both verdicts per still and clip. With 'on', redraw and re-render decisions come from Decisions, and GenerationLog shows gemini-decision-1 at about $0.0005 per clip check. scdet flags b02f6925#c9 and 40be4d85#c0 and none of the 10 fine labelled clips. Unit tests cover the answer mapping and the scdet parse.

## Test steps

—

## Thread
2026-12-08T13:32:44+05:30 aquib N: created ticket, status: - -> open
2026-12-08T13:32:56+05:30 aquib N: linked decision D-126 (Render QA reads with the Gemini Decisions API, not flash; shadow first)
2026-12-08T13:35:03+05:30 aquib N: REVISED (aquib N asked for config, not a flag). Not yet approved, so this note REPLACES the Understanding and Plan above; coord has no command to rewrite them in place.

UNDERSTANDING (revised): which model reads QA should be configuration, chosen per check, not a code flag. The model catalog already does this: it is the published 'models' config bundle (changed through the admin model routes, live without a deploy), it resolves each step to a model by request, then user pick, then tier, then step default, and it pins the result on the render. So gemini-decision-1 becomes one more vision model in the catalog, and the QA steps read with whatever model resolves. The deterministic checks (seam, dark clip, grid, the new scene jump) stay in flags.ts with their on/off and thresholds, which is where they are configured today. Assumptions: (1) pickTakeV1 moves to its own step (render.takePick) so that choosing Decisions for clip QA does not move the take pick, which stays on flash; (2) shadow is configured in the catalog too, as an optional per-step 'shadow' model: the resolved model acts and the shadow one is only logged; (3) the seed keeps flash as default with Decisions as shadow, and switching means publishing a catalog with Decisions as default; a tier can differ (e.g. hero on flash); (4) the raw fetch, the 0.5 cut-off, one read on hero when Decisions reads, and the scdet threshold measured on the labelled clips are unchanged from the original.

PLAN (revised):
1. Catalog seed: add gemini-decision-1 (kind vision, adapter google-decisions, capabilities input.image + output.decision, pricing $0.10/M in, $0 out); add the adapter to ADAPTERS_BY_KIND_V1.vision; MODEL_PRICING entry.
2. Steps: render.frameGate and render.clipQa accept output.json_schema OR output.decision; new step render.takePick for pickTakeV1 (json_schema only).
3. Policy: optional steps[step].shadow, validated like 'allowed' in catalogV1 and its payload schema; seed sets it to gemini-decision-1 for both QA steps.
4. src/services/models/decisionsV1.ts: the raw-fetch adapter through the existing call gate, with token logging.
5. Move the answer mapping and DECISION_CRITERIA_V1 from the spike into src; readFramesV1 branches on the resolved model's adapter; runs the shadow model alongside when set and records both verdicts plus disagreements (anchor/clip record, PostHog eval event).
6. Hero strict: one read when the resolved reader is a decisions adapter.
7. Scene-jump: ffmpeg scdet in the clip check, flags.render.sceneJump (on/off) and its threshold in flags.ts, a new 'jump' failure kind acted on like reversal.
8. The spike script imports from src; unit tests for mapping, policy validation (shadow) and the scdet parse; one standard render with shadow on, then compare.

ACCEPTANCE (revised): with the seed, renders behave as today and record both readers' verdicts. Publishing a catalog with gemini-decision-1 as the render.clipQa default (or for one tier) changes the reader for new renders only, with no deploy, and GenerationLog shows it at about $0.0005 per clip check. The take pick stays on flash whatever clipQa resolves to. scdet flags b02f6925#c9 and 40be4d85#c0 and none of the 10 fine labelled clips.
2026-12-08T13:35:04+05:30 aquib N: linked decision D-127 (Render QA reader is chosen in the model catalog (config), with Decisions available and shadowed first)
2026-12-08T13:35:34+05:30 aquib N: status: open -> approved
2026-12-08T13:46:00+05:30 aquib N: BUILT (uncommitted). gemini-decision-1 is a catalog model (adapter google-decisions, caps input.image + output.decision, $0.10/M in). render.frameGate/clipQa accept JSON or decisions; a decisions-only model is refused for every other step. New step render.takePick (pickTakeV1) stays on flash. policy.steps[step].shadow (validated; seed: Decisions on both QA steps). A catalog published before render.takePick existed falls back to the seed's rule for it. readFramesV1 reads with whatever the step resolves to (pinned per render), runs the shadow alongside on the first read only, and stores verdict.shadow {model, verdict, failures, peopleSeen} on anchor.gate and clip.clipCheck. Hero strict = one read when the reader is Decisions. Admin smoke test calls Decisions with one yes/no. Spike script imports the mapping from src. Live: seed run = flash decides + Decisions logged (clip 0cff679c#c2: both flag location); Decisions pinned on hero strict = 1 read, 2.2s vs flash 49s. NOT BUILT: scene-jump check (plan step 7). Measured scdet on the 13 labelled clips over the shipped range: broken b02f6925#c9 max 1.8, 40be4d85#c0 2.9; fine 502cf0a3#c1 4.3, b02d63e7#c21 2.5, 40be4d85#c9 2.7. No threshold separates them (a hard cut scores >10): these are morphs, not cuts. Dropped rather than guessed. Shadow not pinned per render (it never acts). Pre-existing test failures unchanged (posthog.test, captchaBypass, videoVersions unhandled error).
TEST STEPS (paste into Test steps):
1. Start a standard render with no catalog change. In Mongo, the plan's anchors[].gate and clips[].clipCheck each carry shadow: {model: 'gemini-decision-1', verdict, failures}; the render behaves as before.
2. GenerationLog for that job: rows fn checkFrameV1/checkClipV1 with model gemini-decision-1, completionTokens 0, about $0.0005 per clip check.
3. Admin models console: publish the catalog with policy.steps['render.clipQa'].default = 'gemini-decision-1', test it (the Decisions row says ok), make it live. A new render's clip checks log gemini-decision-1 as the acting reader, with no shadow and no flash checkClipV1 rows; hero logs one read per clip. A render started before that keeps flash.
4. In that render, hero pickTakeV1 rows are still gemini-3-flash-preview.
2026-12-08T13:50:45+05:30 aquib N: CHANGED (aquib N asked): shadow off by default. Seed now makes gemini-decision-1 the default reader for render.frameGate and render.clipQa; no step has a shadow. Shadow stays configurable per step in the catalog: set policy.steps[step].shadow (e.g. gemini-3-flash-preview) to turn it on; remove it to turn it off. Flash stays allowed on both steps, so publishing it as default switches back, no deploy. Golden resolver test now expects Decisions for the two QA steps. Live, production path, seed: 11/13 labelled clips match the labels (caught the bus 0cff679c#c2, passed all 10 fine; missed the two morphs b02f6925#c9 and 40be4d85#c0, as in the spike), clip check p50 ~2.9s, ~5.1k input tokens = ~$0.0005, 0 output. Shadow switched on in-process: flash's verdict stored beside Decisions' (both: location). Take pick resolves to flash.
TEST STEPS (replace the earlier ones):
1. Deploy, run one standard render. GenerationLog: checkFrameV1/checkClipV1 rows are gemini-decision-1 only, 0 completion tokens, ~$0.0005 per clip check; no flash rows for them. gate/clipCheck have no shadow.
2. Hero render: one checkClipV1 row per clip check, and pickTakeV1 rows are gemini-3-flash-preview.
3. Admin models console: publish the catalog with policy.steps['render.clipQa'].shadow = 'gemini-3-flash-preview', make it live. The next render's clips carry clipCheck.shadow {model: 'gemini-3-flash-preview', ...} and flash checkClipV1 rows appear; acting stays Decisions.
4. Publish again without shadow: the next render has no shadow and no flash checkClipV1 rows.
