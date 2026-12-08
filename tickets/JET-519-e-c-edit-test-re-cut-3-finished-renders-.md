---
id: JET-519
title: E-C edit test: re-cut 3 finished renders with fast cuts, still push-ins and chorus reuse, judged blind ($0 generation)
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: open
created: 2026-12-08T11:47:44+05:30
updated: 2026-12-08T11:47:44+05:30
decisions: 
---

## Request

Make an edit-heavy version B of 3 finished Standard renders from their existing clips and stills only, and run a blind A/B. This test decides whether the cost plan rests on editing or on cheaper models (docs/strategic-audit/15 §4 E-C).

## Understanding

This is an experiment, not a product change. Nothing new is generated. Assumptions: (1) the clips and anchor stills of at least 3 recent Standard renders are still in GCS. (2) The faster pace can go behind a flag in subShotV1 (DEFAULT_PACE_V2 loud:'beat', mid:'half'), or into a per-plan override used by recut; I'll pick whichever touches fewer files and say which. (3) Still push-ins and chorus reuse may be done with hand-run ffmpeg for the test; building them into the product is a later request, only if this passes. (4) The judges are the founder, 2 team members and up to 10 outside artists from the E-B pilot. The founder runs the form.

## Plan

1. Pick 3 Standard renders with clips and stills still in GCS. 2. Add the pace flag (default off) and re-cut each render with it via recutV1. 3. For each, replace the 30% lowest-energy shots with ffmpeg zoompan of their own anchor stills, and rebuild chorus 2 and 3 from chorus 1 clips with a punch-in crop (hand-run script under scripts/rnd/). 4. Measure A and B with scripts/rnd/analyzeVideo.ts against baseline.json, and count the generated seconds B would have needed. 5. Hand over the A/B pairs in random order for blind judging.

## Reason

Standard costs $0.082 per output second, 83% of it generated clips. Our median shot is 6.43s against 0.88s in the reference video. If editing can replace about 35% of generated seconds without judges noticing, Standard drops to about $0.05/s.

## Related files

src/services/render/subShotV1.ts, src/config/flags.ts, scripts/rnd/ (new re-cut script)

## Acceptance criteria

Go: B is preferred or tied in at least 50% of judgements, B's median chorus shot is at most 2s, and B needs at least 35% fewer generated seconds. Partial go: fast cuts win but the stills are noticed, so ship the pace flag only. No-go: B loses in more than 60% of judgements.

## Test steps

—

## Thread
2026-12-08T11:47:44+05:30 aquib N: created ticket, status: - -> open
