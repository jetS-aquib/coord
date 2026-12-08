---
id: JET-526
title: Move still and clip QA from flash to the Gemini Decisions API behind a flag (shadow first), plus a free scene-jump check inside clips
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: open
created: 2026-12-08T13:32:44+05:30
updated: 2026-12-08T13:32:56+05:30
decisions: D-126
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
