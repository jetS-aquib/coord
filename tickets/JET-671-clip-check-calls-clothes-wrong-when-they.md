---
id: JET-671
title: Clip check calls clothes wrong when they are only out of frame, and spends a retake on it
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-31T00:16:35+05:30
updated: 2026-12-31T00:26:18+05:30
decisions: 
---

## Request

Stop the wardrobe question from failing a shot because of clothes the camera cannot see.

## Understanding

frameGateV1.ts asks 'is each visible person dressed as described?' and gives the whole outfit. In a close shot the trousers, bare feet or anklet are out of frame, and the model answers no. Assumption: it is the wording, not the model. In the first two Seedance films, duet shot 6 (a chest-up singing shot) failed on this, and shot 11 was filmed again for it. Shots 7 and 9 also failed, but they were filmed from words alone (fixed under JET-568), so their failures may be real. The same question is asked of stills and of Omni films, so it was not changed in passing.

## Plan

1. Collect saved wardrobe failures and mark by eye which are real.
2. Add one sentence: judge only the clothes that can be seen, ignore anything outside the frame.
3. Run old and new wording on the same frames, wrong-outfit cases included. Keep it only if false failures fall and real ones are still caught.

## Reason

A false failure uses one of the film's few retakes (about 1.40 to 1.60 USD each on Seedance), and can leave a good shot out of the cut.

## Related files

src/pipeline/qa/frameGateV1.ts, src/pipeline/qa/qaRegistryV1.ts

## Acceptance criteria

On saved frames, close shots no longer fail for clothes out of frame, and every real wrong outfit still fails.

## Test steps

—

## Thread
2026-12-31T00:16:35+05:30 aquib N: created ticket, status: - -> open
2026-12-31T00:26:18+05:30 aquib N: status: open -> approved
2026-12-31T00:40:16+05:30 aquib N: Built, not committed. Root cause: the clothes question was one of the few yes/no questions with no description of yes and no. Added both, plus one sentence: judge only the clothes you can see. Scored old and new wording on the same frames: correct clothes failed by mistake 34 of 48 -> 2 of 48; truly wrong outfits caught 11 of 11 both ways; outfits changed on purpose 26 of 26 both ways. A missing dupatta and a stained hem no longer fail. Full tests pass except the 2 known adminConsole ones.
2026-12-31T01:42:46+05:30 aquib N: Third film: 8 of 8 stills and 7 of 7 clips passed with the new wording, no retake spent on clothes. By eye the clothes are right in every shot.
