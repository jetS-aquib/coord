---
id: JET-609
title: Mobile: the five-step journey, alongside Iris, and editing a finished video by timestamp
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: review
created: 2026-12-25T02:52:25+05:30
updated: 2026-12-31T01:26:40+05:30
decisions: 
---

## Request

Give mobile the same five steps as Iris (JET-607), designed together and released close together.

## Understanding

Five steps, the same on web and mobile, made from today's screens: 1 Song (with shape and song part; lyrics shown only when unsure, with a link to check them), 2 People (photos and cast, asked while the song is read), 3 Story (three ideas, each signed by a director, first one chosen; quality and price beside the button), 4 Plan (today's call sheet, one approval), 5 Film (watch, then 'Change this shot'). One 'More control' per screen holds everything else. Mobile has the same seven steps today as web. It already edits scenes of a finished film from a sentence; what is new is saying a time ('at 1:05'). Not ready to build until the shared sketch is agreed and the routes for story ideas exist. The parity requests (JET-610, JET-611, JET-612, JET-613, JET-614) come first and do not wait. The current build keeps its own journey and must keep working for as long as people have it.

## Plan

Revised 2026-12-30: the missing routes for three story ideas and 'What really happened?' are now their own request, JET-664, which writes the contract first. Until then the Story step can show the top three directors with their one line, which the server already sends. Order: sketch tried by five people, JET-664's contract, then this. The timestamp editing stays in batch 9 and must stop at a clip's good part (JET-658).

Revised 2026-12-29: People and places are taken out: that step is JET-645, built first. Lyrics upload and fixes are JET-634. This keeps the rest.

1. Agree one clickable sketch for web and phone, then revise this against the contract.
2. Song, People, Story, Plan, Film, with a step rail and the same button words as web.
3. Editing: pause, say or type the change, see the price, apply, undo.
4. Keep old projects opening in the new journey.

## Reason

Same product on both apps, without rebuilding it twice.

## Related files

src/app/(create), src/lib/generation.ts

## Acceptance criteria

To be written with the contract.

## Test steps

1. Start a new video and pick a song. Song shows "N lines of lyrics" with a link to check them, and the title and shape.
2. Continue to "Who's in it?" and skip it. Lyrics opens by itself only if we are unsure of a line.
3. "Which story?" shows three stories after about half a minute, the first one chosen. Pick another; try "Show three others", "Change the words" and "What really happened?".
4. Open More control and change the director: the story stays and the name under it changes.
5. Choose the quality, see the price change, and tap "Make the plan". It always stops at "Does this look right?" before anything is filmed.
6. On Home, open a draft saved before this change: it opens on Story with its director's words.

Editing a finished video by timestamp is not in this; it stays in batch 9.

## Thread
2026-12-25T02:52:25+05:30 aquib N: created ticket, status: - -> open
2026-12-26T15:33:24+05:30 aquib N: Revised 2026-12-26: same five steps as web, alongside Iris instead of after it; parity requests split out.
2026-12-30T12:33:41+05:30 aquib N: Understanding or plan updated 2026-12-30 while preparing batch 7; still waiting for approval.
2026-12-30T16:32:51+05:30 aquib N: JET-664's contract is written: POST /api/v1/music-videos/story-ideas in api-music-videos.md, with what to send, what comes back and what to show when it fails. It is built in the backend, not committed yet. The plan here can now be revised against it.
2026-12-30T17:33:00+05:30 aquib N: status: open -> approved
2026-12-30T17:38:35+05:30 aquib N: status: approved -> in_progress
2026-12-31T00:53:10+05:30 aquib N: Built on mobile, not committed yet, following JET-607. Song, People, Story, Plan, Film, with three ideas on Story and one approval on Plan. Test steps are filled in. Not in it: editing a finished video by timestamp, which stays in batch 9, and the try-out with five people.
2026-12-31T01:26:40+05:30 aquib N: Committed on mobile as 5d0b340, not pushed.
2026-12-31T01:26:40+05:30 aquib N: status: in_progress -> review
