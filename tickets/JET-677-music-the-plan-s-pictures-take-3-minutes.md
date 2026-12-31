---
id: JET-677
title: Music: the plan's pictures take 3 minutes even for a 2-shot film
from: iris
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-31T13:36:53+05:30
updated: 2026-12-31T13:38:18+05:30
decisions: 
---

## Request

Make the pictures before the plan screen arrive sooner on short films, without losing the picture checks.

## Understanding

From the crew log of three renders, time from the shots being written to the key frames being checked: 34 shots on 2026-12-15 took 109 s, 23 shots on 2026-12-17 took 73 s, 2 shots on 2026-12-31 took 181 s. So the preparation before the shots is what is slow, not the shots. Reading the code (not measured step by step): renderAnchorsV1 in casting/stillsV1.ts waits for each of these in turn: cast sheet, place pictures, portraits, set pictures (itself two rounds), scene plan, crowded places, then the stills in two waves with a check on each. The place pictures are drawn with nobody in them and no cast sheet, so they look free to run beside the cast sheet and portraits. Portraits do need the cast sheet, and the set pictures need the portraits and place pictures. I am assuming plan.timings on that render shows which step cost the most.

## Plan

1. Read plan.timings and the log of the 2026-12-31 2-shot render to find the slowest steps. 2. Draw the place pictures at the same time as the cast sheet and portraits. 3. Draw only the set pictures (side, back, extra views) that the film's shots use. 4. Check whether the extra still after the last shot is still used, now that no shot is pinned to an end picture; if not, stop drawing it. 5. Compare time and picture quality on the same 2-shot film.

## Reason

aquib N waited about 4 minutes for a 2-shot plan (51 s writing, 3 min 1 s pictures) while testing JET-675.

## Related files

src/pipeline/casting/stillsV1.ts, platesV1.ts, filmSetsV1.ts

## Acceptance criteria

A 2-shot film reaches the plan screen clearly sooner than the 3 min 52 s measured on 2026-12-31, and its pictures pass the same checks.

## Test steps

—

## Thread
2026-12-31T13:36:53+05:30 aquib N: created ticket, status: - -> open
2026-12-31T13:38:18+05:30 aquib N: status: open -> approved
2026-12-31T13:50:24+05:30 aquib N: Built, not committed. Pictures drawn side by side: 110 and 132 s on copies of the 2-shot film, against 175 s the old way at the same time. The still after the last shot is dropped. Step 3 not done: the scene plan picks a view after seeing them all, and saved films use all four.
2026-12-31T13:54:29+05:30 aquib N: Checked from iris: no change needed there. Iris never used the last still, and the waiting text still fits.
