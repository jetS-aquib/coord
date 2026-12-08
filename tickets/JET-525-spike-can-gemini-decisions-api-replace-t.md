---
id: JET-525
title: Spike: can Gemini Decisions API replace the vision QA calls (still gate, clip QA, hero pick)? Offline, no production change
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-08T12:36:44+05:30
updated: 2026-12-08T12:38:06+05:30
decisions: 
---

## Request

Measure whether gemini-decision-1 (Decisions API) can answer our three vision QA checks as well as gemini-3-flash-preview does today, and how much faster and cheaper it is.

## Understanding

Our QA already asks closed questions: booleans plus a people count, with failure sentences templated in gateFailuresV1, so losing free text costs only the appended note and the picker reason, which is only logged. Assumptions: (1) the stored verdicts on completed renders are a fair comparison, with the default-vs-default noise floor from visionThinking.ts as the bar, not ground truth; (2) our AI Studio key and Google credits cover gemini-decision-1, which is unverified; (3) the REST endpoint can be called with a raw fetch, so @google/genai stays at 2.17 (decisions needs >=3.2). Out of scope: seam MAD, the dark-clip probe and grid crop stay deterministic; the correction rewrite stays on the text model.

## Plan

1. scripts/rnd/decisionsQa.ts, copied from scripts/rnd/visionThinking.ts.
2. askDecisionsV1: raw fetch to the v1beta decisions endpoint, inline base64 frames (same frames via readFramesV1 / grabFramesV1).
3. Map answers to FrameReadingV1 (noul>0.5, people=argmax choice plus a can't-tell option) and reuse gateFailuresV1 / worthRedrawingV1 / worthRerenderingV1 unchanged.
4. Pair pick: choice A/B/tie on hero clips with stored pairPick.
5. Report agreement per kind vs the noise floor, p50/p95 latency, $ per call vs GenerationLog, confidence distribution.
6. Go/cascade/no-go per site; if go, file a separate build request plus a decision record.

## Reason

QA is a large share of render time and spend. Clip QA runs at HIGH thinking with 6-7 images, and hero can spend about 6 vision calls per shot. Decisions bills no output or thinking tokens, $0.10/M input, and answers in about 150-250 ms.

## Related files

scripts/rnd/decisionsQa.ts

## Acceptance criteria

Table per QA site and failure kind: agreement with stored verdict vs the flash noise floor, latency, cost per call, plus a go/cascade/no-go per site. No production code changed.

## Test steps

—

## Thread
2026-12-08T12:36:44+05:30 aquib N: created ticket, status: - -> open
2026-12-08T12:38:06+05:30 aquib N: status: open -> approved
