---
id: JET-551
title: Clip QA misses a body that flips front-to-back mid-walk (mv_1797417149897_0qbvhq shot 0)
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-16T16:24:47+05:30
updated: 2026-12-16T16:33:55+05:30
decisions: 
---

## Request

Shot 0 of mvr_1797417149897_7d551bec: the man's shirt front becomes his back in one frame (~1.7s) while he keeps walking. Clip QA passed it. QA should catch it and reshoot.

## Understanding

QA reads 6 frames ~1.1s apart, so it sees 'front' then 'back' and reads a turn; the neck-twist question is only asked on spin shots. Assumption: a per-clip video read on Gemini Flash (~4.6k input tokens) is an acceptable QA cost on every tier that has clip QA. No flag (D-134: quality fix).

## Plan

1. Gemini watches each clip as video (8 fps) for a front/back flip and names the second.
2. On a claim, two frames 0.3s apart around it are checked; only a confirmed flip fails the clip (kind flip).
3. flip is in CLIP_QA_ON_V1, so it is reshot like reversal/twist.
4. Measured: catches shot 0; 0 false fails over the other 7 shots and 57 shots of 3 other renders (17 claims, all rejected by the pair).

## Reason

Tried first: a frame question at 6 frames (missed), 12 frames (5/8 good shots read as panels), Decisions over 16 frames (0.13, same as good shots), video alone (flagged 3-4 good shots per run).

## Related files

src/services/render/clipQaV1.ts, src/services/render/clipCheckV1.ts, src/services/render/frameGateV1.ts, src/services/render/qaRegistryV1.ts, src/services/models/llm.ts

## Acceptance criteria

Re-checking mvr_1797417149897_7d551bec fails shot 0 with flip and passes the other 7; a new render with a flip reshoots that shot.

## Test steps

1. Restart the music backend and render any song with a walking shot.
2. In the backend log, a checked shot prints nothing extra, or `[ClipQaV1] flip claimed at Xs (...) — confirmed / not seen in the frame pair`.
3. On a confirmed flip, that shot's clip check shows `fail flip` and the shot is reshot once.
4. Shots without a flip pass as before.

## Thread
2026-12-16T16:24:47+05:30 aquib N: created ticket, status: - -> open
2026-12-16T16:33:37+05:30 aquib N: status: open -> approved
2026-12-16T16:33:55+05:30 aquib N: status: approved -> in_progress
2026-12-16T16:33:55+05:30 aquib N: status: in_progress -> review — built and measured before approval; test steps filled in
2026-12-16T17:12:46+05:30 aquib N: Browser audit: 2 flips fired on mvr_1797339797036_bc902253 (shot 5 dance, shot 12 glance); both were real fast turns. Confirm step now uses 5 frames 0.1s apart and asks for a side-on frame in between: real flip confirmed 2/2, both false ones rejected 2/2.
