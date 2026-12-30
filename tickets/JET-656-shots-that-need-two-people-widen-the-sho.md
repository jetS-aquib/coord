---
id: JET-656
title: Shots that need two people: widen the shot instead of turning the partner into a stranger
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-29T19:10:33+05:30
updated: 2026-12-30T11:58:34+05:30
decisions: 
---

## Request

When the action of a shot needs two named people (offering a rose, stepping beside, holding something together), frame it wide enough for both. Never rewrite one of them as 'someone in the background' while the action still depends on them.

## Understanding

Found on 2026-12-29 in the call sheet of the Heroine test film (mv_1798550978349_0ll767, local, nothing filmed). 7 of 33 shots are affected: 2, 5, 9, 15, 20, 25 and 33. The last one is the end of the film: the story says the two leads hold the rose together, but the shot says 'the lead and someone in the background hold the rose', and the still shows him alone with it. Cause, read in the code: the shot size is set before the action is written, PEOPLE_CAP_V1 allows one named person in a close or medium close shot, and continuityV1 replaces the others by text (JET-553, made to stop two faces in one close-up). The partner then has no reference picture, so an unknown person may be filmed in their place. Assumptions: the one-person rule for real close-ups stays; only shots whose action uses both people change; lip-sync shots keep their singer and size. Seen in one film so far, not measured on others.

## Plan

1. Count over saved local plans how many shots have this, by size. 2. Test first with the seven Heroine shots. 3. In continuityV1's step: when a dropped person is named in the action and the shot is not a singing shot, change the size to medium (two people) and keep both; otherwise leave them out of the action instead of adding a stranger. 4. Keep the film's mix of sizes: check the share of close shots before and after on the saved plans. 5. Redraw the seven stills with Google credits and compare by eye. No API change.

## Reason

The story's key moments lose the partner, so the film reads as separate portraits.

## Related files

src/pipeline/planning/continuityV1.ts and its test; the step that sets shot sizes

## Acceptance criteria

In a new plan of Heroine no shot's action depends on 'someone in the background', the last shot shows both leads with the rose, and real close-ups still hold one person.

## Test steps

1. In Iris, open /music-video and plan a new video with two people in the story, up to the call sheet.
2. Read the shots: a close shot whose line needs two people is now a medium shot with both. No line says "someone in the background" for one of the leads.
3. Look at the last shot, or any shot where the two hold or offer something: both leads are in the still, in their own clothes.
4. Check that close shots about one person still show only that person.

## Thread
2026-12-29T19:10:33+05:30 aquib N: created ticket, status: - -> open
2026-12-29T19:13:21+05:30 aquib N: status: open -> approved
2026-12-29T19:28:52+05:30 aquib N: status: approved -> in_progress
2026-12-30T11:58:34+05:30 aquib N: status: in_progress -> review
