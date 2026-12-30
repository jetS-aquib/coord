---
id: JET-657
title: Final cut: show a shot's own clip instead of playing its neighbour again
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-30T12:01:03+05:30
updated: 2026-12-30T12:30:30+05:30
decisions: 
---

## Request

In the finished film, a shot whose clip was made should be shown. Do not fill its place by playing the shot next to it a second time.

## Understanding

A clip whose first frame scores over 30 against its still (dropSeamAbove) counts as a different scene and is never shown, not even as a last resort. When no neighbour has unused footage, the neighbour is played again. In Heroine the six scored 31 to 62. Looking at frames, all six are the right place and person, only framed differently from the still; 5 of 6 passed the clip check. Shots 2, 5 and 18 also have a stranger in them. The limit came from one film (Tu Mil Jaaye, 68.7) where the clip really was another scene. Assumption for the dev to confirm: a flawed clip of the right shot is better than a repeat. A black clip, or one showing the reference photo, still never plays. Checked against the later batches on 30 December: none of them covers this. JET-475 (done) set the no-repeat rule and left this one case open. Only accidental repeats are meant: repeating a chorus on purpose (JET-519) stays a separate choice.

## Plan

1. A high score alone no longer bans a clip: it stays the last choice after a neighbour's unused footage, and is shown before anything is repeated. 2. Tell a real different scene apart using what the clip check already knows (its continuity answer), and check that on Heroine and on Tu Mil Jaaye if its clips still exist. 3. Same rule in both places that fill a gap (subShotV1, timelineV1). 4. A singing shot never lends footage, in either place: its mouth would be off the words (batch 8). Today the last resort in subShotV1 allows it. If a clip really cannot be shown, fill with footage not seen yet from anywhere in the same part of the song before repeating. 5. Tests, then cut Heroine again from its existing clips: no filming. This only checks the repeats; the batch 9 test of the editor stays its own step and starts from this cut.

## Reason

The dev saw the same thing happen two or three times in the Heroine film (mvr_1798550978349_5ef7562e). 6 of 33 shots (2, 5, 7, 12, 18, 24) are missing from the cut and a neighbour is played again in each place: 37 of 212 seconds. A 21 second film from 28 December has 7.6 seconds of it.

## Related files

src/pipeline/assembly/subShotV1.ts, src/pipeline/assembly/timelineV1.ts, their tests

## Acceptance criteria

Heroine cut again from the same clips repeats no footage and shows all 33 shots. A black clip and a photo clip still never play. No new filming, no new AI call.

## Test steps

1. Watch ~/Downloads/heroine-film/heroine-recut-no-repeats.mp4 (the same clips, cut again).
2. Look at 0:08, 0:26, 0:40, 1:14, 1:52 and 2:30: each now shows a new shot, not the one next to it again.
3. Nothing in the film should play twice.

## Thread
2026-12-30T12:01:03+05:30 aquib N: created ticket, status: - -> open
2026-12-30T12:04:26+05:30 aquib N: status: open -> approved
2026-12-30T12:30:29+05:30 aquib N: status: approved -> in_progress
2026-12-30T12:30:30+05:30 aquib N: status: in_progress -> review
2026-12-30T12:33:42+05:30 aquib N: Committed as aed6a4c, not pushed.
2026-12-30T13:09:04+05:30 aquib N: The dev watched the new Heroine cut on 30 December: it is good. They keep the saved film as it is.
