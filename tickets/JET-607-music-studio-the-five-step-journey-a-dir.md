---
id: JET-607
title: Music studio: the five-step journey, a director who pitches three ideas, and editing a finished video by timestamp
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: approved
created: 2026-12-25T02:52:21+05:30
updated: 2026-12-30T16:24:16+05:30
decisions: 
---

## Request

Make the journey simpler, and let people change one moment of a finished video in plain English.

## Understanding

Five steps, the same on web and mobile, made from today's screens: 1 Song (with shape and song part; lyrics shown only when unsure, with a link to check them), 2 People (photos and cast, asked while the song is read), 3 Story (three ideas, each signed by a director, first one chosen; quality and price beside the button), 4 Plan (today's call sheet, one approval), 5 Film (watch, then 'Change this shot'). One 'More control' per screen holds everything else. Only on /music-video. Scene editing of finished films is its own request (JET-615) and does not wait for this. This is direction, not a buildable spec yet: the backend routes for ideas, timeline and timestamp edits do not exist, and depend on JET-603 and on the story and editing tests passing. It builds on JET-570's step shell. The step change is released as one update; the small fixes before it are not held back. A clickable sketch for web and phone is agreed first.

## Plan

Revised 2026-12-30: the missing routes for three story ideas and 'What really happened?' are now their own request, JET-664, which writes the contract first. Until then the Story step can show the top three directors with their one line, which the server already sends. Order: sketch tried by five people, JET-664's contract, then this. The timestamp editing stays in batch 9 and must stop at a clip's good part (JET-658).

Revised 2026-12-29: People and places are taken out: that step is JET-644, built first, so step 2 below is only fitting it into the five steps. Lyrics upload and fixes are JET-633. Permanent shot names and the saved cut that editing needs are built (JET-603); the route for three story ideas is not.

1. Wait for the backend contract in api-music-videos.md, then revise this plan before approval.
2. People, asked during the song read; face and rights problems shown here.
3. Story: three ideas signed by directors; pick, mix or write your own. Until the story writer is ready, the top three directors with their one-line take.
4. Plan: the call sheet reduced to people, places, pictures and price; the rest behind More control.
5. Edit: play, pause, say what to change; see the change and its price; apply; undo.
6. Professional panels behind each step.

## Reason

The finished video is a dead end today, and setup takes seven steps.

## Related files

apps/iris/components/music-studio

## Acceptance criteria

A new user makes a film without opening an advanced panel; "at 1:05, make her dupatta red" changes only that shot and can be undone; existing videos and drafts still open.

## Test steps

—

## Thread
2026-12-25T02:52:21+05:30 aquib N: created ticket, status: - -> open
2026-12-26T15:33:24+05:30 aquib N: Revised 2026-12-26 after auditing the live studio: five steps shared with mobile, one approval, one More control per screen, finished-film scene editing split out.
2026-12-30T12:33:41+05:30 aquib N: Understanding or plan updated 2026-12-30 while preparing batch 7; still waiting for approval.
2026-12-30T16:24:16+05:30 aquib N: status: open -> approved
2026-12-30T16:32:51+05:30 aquib N: JET-664's contract is written: POST /api/v1/music-videos/story-ideas in api-music-videos.md, with what to send, what comes back and what to show when it fails. It is built in the backend, not committed yet. The plan here can now be revised against it.
2026-12-30T16:35:02+05:30 aquib N: Asked before starting: the dev chose to build the real screens now instead of a separate sketch. Five people try the working version at desktop and phone width; that replaces the sketch step in the plan.
2026-12-30T16:38:23+05:30 aquib N: Plan against JET-664's contract: rail Song, People, Story, Plan, Film. Lyrics stay a screen, opened by a link on Song, and by itself only when no words were heard or some are doubtful. Story: three ideas, first chosen, its words can be changed, 'What really happened?' rewrites all three; a starter look or 'Make another' keeps its own story as the first card and asks for ideas only on request; no ideas = first three directors. Director, picks, style, special, lyrics look, video model, lip sync sit in More control. Quality with its price is beside the one button, which makes the plan. 'Film now' without a preview goes: one approval, on the plan. No blank 'write your own' box, because the picks always win over the pitch on the server.
2026-12-30T16:44:40+05:30 aquib N: Built in iris, not committed. Song, People, Story, Plan, Film; story ideas and the true story come from JET-664; everything else on the Story step is under More control. 97 tests, type check and lint pass. Checked in Chrome up to the start request with story ideas, pitch and start faked, at desktop width and in a 390px panel. Not checked: real story ideas, the Plan and Film screens, a real phone, and the five-person try-out.
2026-12-30T16:50:54+05:30 aquib N: Committed in iris as 936511ec, not pushed.
