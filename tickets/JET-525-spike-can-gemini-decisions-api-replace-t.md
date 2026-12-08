---
id: JET-525
title: Spike: can Gemini Decisions API replace the vision QA calls (still gate, clip QA, hero pick)? Offline, no production change
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-08T12:36:44+05:30
updated: 2026-12-08T13:35:04+05:30
decisions: D-126, D-127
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
2026-12-08T12:46:10+05:30 aquib N: Built: scripts/rnd/decisionsQa.ts (raw fetch, no SDK bump; reuses gateFailuresV1/worthRedrawingV1/worthRerenderingV1 unchanged). First small pass, 3 renders, 6 stills + 4 clips, 0 hero pairs found: stills p50 1.6s vs flash 3.6s, $0.00014 vs $0.00107 per call (~8x); clips p50 3.3s vs 16.5s (both include the local ffmpeg frame grab), $0.00049 vs $0.0097 (~20x). Same redraw decision as stored: stills 83% (flash 83%), clips 100% (flash 100%). Missed 2 stored clip anatomy fails (recorded-only below hero), invented 1 clip panels fail (not acted on). Too small to decide: no stored redraw-driving fail was in the sample. PROPOSED TEST STEPS (coord has no command to set them, so the requester should paste them into the request): 1) npx ts-node --transpile-only scripts/rnd/decisionsQa.ts --selftest prints 'selftest ok'. 2) npx ts-node --transpile-only scripts/rnd/decisionsQa.ts --plans 30 --stills 60 --clips 30 --pairs 20 [--video]: three tables print (per check, per failure kind, every disagreement with a link). 3) Open 3-4 disagreement links and judge by eye. 4) Go where Decisions' 'same redraw decision' and 'redraws kept' match the flash row; cascade candidate where only the confident rows hold; otherwise no-go.
2026-12-08T12:59:11+05:30 aquib N: Full pass, last 30 completed renders (no hero, so the pair pick is untested); sampler now takes redraw-driving stored fails first. CLIPS (40): flash kept 14/20 stored re-render decisions, Decisions on frames 8/19, on whole video 7/20. Per kind kept, flash vs Decisions: people 7/7 vs 7/7, location 5/5 vs 1/5, identity 2/8 vs 0/7, reversal 0/3 vs 0/2, anatomy 3/10 vs 0/10. Flash is noisy on identity and reversal too, but location is a clean loss. Cost per clip check $0.011 vs $0.0005, p50 14.0s vs 3.3s. STILLS (60): same redraw decision 87% vs flash 88%, 8 vs 7 new redraws; catch rate is unmeasurable from stored data because stills that failed were redrawn and are excluded. $0.00104 vs $0.00014, 2.4s vs 1.3s. Cut-off 0.3 instead of 0.5: stills 37 false redraws, no good. Confidence: under 2% of calls had every answer >=0.8, so a confidence cascade would route almost everything back to flash. Reading: clip QA is a no-go; stills are at parity on false alarms but unproven on catches; the pick is untested until hero renders exist. Logs: scratchpad decisionsQa-full.log, -cut03.log, -acting.log.
2026-12-08T13:09:44+05:30 aquib N: Human check (aquib N): clips 9lefcz, ek7iaq, 8csxx5 and mcot26, all stored as re-render fails by flash, are NOT broken; Decisions was right to pass them. Still 1796649299880 (orphan limb) is a Decisions false alarm: both arms are raised and attached. Still 1796712646129 (location) can't be judged: the plan says balcony but the shot line says wooden paneling. Added per-question true/false criteria (DECISION_CRITERIA_V1; --bare turns them off) and reran Decisions on the same sample. STILLS: same redraw decision 95% (flash 88%, bare Decisions 87%); 3 unneeded redraws (flash 7); the orphan-limb false alarm is gone. CLIPS on frames: verdict agreement 78% (flash 80%); kept 8/20 stored re-render decisions, but every disagreement checked by eye so far was a flash false alarm. People count 7/7. Panels false alarms down from 10 to 2. Sending whole video is worse (panels 24): drop it. Still to label: 5 clips (e0cko5, pux440, noh395, jrbhm8, 27f53c) plus the 5 location clips.
2026-12-08T13:26:23+05:30 aquib N: Human labels, round 2 (aquib N), on 13 clips that flash stored as re-render fails. Really broken (3): b02f6925#c9 (location right for 1-2s, then changes completely), 0cff679c#c2 (inside a bus, not a rooftop parking lot), 40be4d85#c0 (a glitch teleports the character backwards and shrinks them). Fine (10): 40be4d85#c9/c11/c12, 502cf0a3#c1, b02d63e7#c19/c21, 21e710ad#c15, 6edf904d#c3 (close-up, can't judge the room, so pass), 98761404#c6, d6b97845#c1 (only the red banners missing). Re-asked Decisions with criteria on those 13 (--ids): it caught the bus (location) and passed all 10 fine clips. It missed c9 (answered panels, which we don't act on) and c0. Flash: 3/3 caught, 10/10 false alarms. Score on these 13: Decisions 11 right, flash 3 right. Both misses are mid-clip jumps (a place change, a one-frame teleport); a deterministic scene-cut check (ffmpeg scdet) may catch those for free. Also found: the reference sheet is cast only, with no location in it; hand-object misses (jrbhm8: hands grab at air) are a kind nobody asks about.
2026-12-08T13:32:56+05:30 aquib N: linked decision D-126 (Render QA reads with the Gemini Decisions API, not flash; shadow first)
2026-12-08T13:35:04+05:30 aquib N: linked decision D-127 (Render QA reader is chosen in the model catalog (config), with Decisions available and shadowed first)
