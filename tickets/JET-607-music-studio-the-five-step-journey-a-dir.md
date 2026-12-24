---
id: JET-607
title: Music studio: the five-step journey, a director who pitches three ideas, and editing a finished video by timestamp
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: open
created: 2026-12-25T02:52:21+05:30
updated: 2026-12-25T02:52:21+05:30
decisions: 
---

## Request

Make the journey simpler, and let people change one moment of a finished video in plain English.

## Understanding

Song, Director and idea, Look, Film, Edit, for everyone; professionals open any automatic choice (script, shots, takes, timeline) and can lock it. This is direction, not a buildable spec yet: the backend routes for ideas, timeline and timestamp edits do not exist, and depend on JET-603 and on the story and editing tests passing. It builds on JET-570's step shell. Released as one update, not in pieces, so users are not confused.

## Plan

1. Wait for the backend contract in api-music-videos.md, then revise this plan before approval.
2. Director and idea: the chosen director pitches three ideas; pick, mix or write your own.
3. Look: cast, clothes, places, price, with face and rights problems shown here.
4. Edit: play, pause, say what to change; see the change and its price; apply; undo.
5. Professional panels behind each step.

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
