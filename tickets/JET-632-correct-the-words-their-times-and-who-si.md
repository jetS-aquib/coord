---
id: JET-632
title: Correct the words, their times and who sings, before filming
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-28T00:47:28+05:30
updated: 2026-12-29T18:05:24+05:30
decisions: D-168, D-169
---

## Request

Let a person fix a word, a line's time, the singer of a line, or an echo's lips, and use the fix everywhere.

## Understanding

Today only a line's text can change (PUT /lyrics), matched by its start and end; a voice can be moved to another cast member on the call sheet, but a wrongly labelled line cannot be fixed. Add optional fields for time, singer and echo lips, plus adding, splitting and joining lines. Fixes are per person and survive a new read of the song. Only add to the API: the installed app sends text only and must keep the same result. A text change times just that line again; it does not read the song again. Assumption: on a plan waiting for a yes, a singer fix updates its singing shots; a finished film only gets new captions, as now.

## Plan

1. Tests first, including the installed app's exact requests.
2. Give lines a permanent id, returned beside start and end; old clients still match by time.
3. Extend PUT /lyrics with optional time, singer and echo choice; add, split and join.
4. Time only the changed lines again.
5. Return words, singers and echoes on GET song-read as optional fields.
6. Update singing shots on plans in review through planChangesV1.
7. Contract updated for web and mobile.

## Reason

Even at 95% a song has wrong words, and only the person knows who should sing.

## Related files

src/modules/musicVideo/v1/lyricsRoutesV1.ts,src/modules/musicVideo/v1/songReadReplyV1.ts,src/pipeline/song/lyricsEditV1.ts,src/pipeline/run/planChangesV1.ts

## Acceptance criteria

Each kind of fix shows in the song read, the plan and the captions; undoing it brings back what was heard; mobileBuild19.contract.test.ts passes unedited.

## Test steps

—

## Thread
2026-12-28T00:47:28+05:30 aquib N: created ticket, status: - -> open
2026-12-28T00:51:53+05:30 aquib N: status: open -> approved
2026-12-29T17:13:48+05:30 aquib N: Checked 2026-12-29. Still needed. Already built: a corrected line keeps the times of the words that stayed (JET-640), corrections survive a new read (JET-640) and a change from quick times to voice times (JET-629). Left: line ids, time, singer and echo choices, add, split, join, and timing only the changed line on the voice.
2026-12-29T18:05:15+05:30 aquib N: linked decision D-168 (Lyric fixes are sent by line id and change only that line; text-only saves keep replacing)
2026-12-29T18:05:24+05:30 aquib N: linked decision D-169 (Lyric fixes go line by line, by id; a text-only save still replaces only text)
2026-12-29T18:05:42+05:30 aquib N: Built and tested, not committed. PUT /lyrics takes lines by id (time, words, singer, add, remove, undo) and echo choices; song-read returns ids, voices, echoes and removed lines. Contract api-music-videos.md and D-169. Two differences from the plan: a line's id is the time it was read with, so it changes when the song is read again (the corrections move, an old screen gets a 409); and split and join are sent as a changed line plus an added or removed one. An echo choice is saved but moves no lips yet. A shot that never had a singer does not gain one from a singer fix: re-plan it.
2026-12-29T18:09:20+05:30 aquib N: Committed as fc26cf6, not pushed.
