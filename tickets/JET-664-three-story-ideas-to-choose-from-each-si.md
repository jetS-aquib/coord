---
id: JET-664
title: Three story ideas to choose from, each signed by a director, and a place to say what really happened
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-30T12:33:08+05:30
updated: 2026-12-30T16:33:42+05:30
decisions: D-175
---

## Request

Give the apps three short ideas for this song, so the Story step can ask 'Which story?', and take the person's own true story.

## Understanding

JET-607 and JET-609 both wait for this, and it was never filed. Today /brief gives one director's pitch, after a director is picked. The Story step needs three ideas of different kinds, each with its director, the first already chosen, before anything is picked. As little new as possible: a chosen idea goes back as things a film already takes, its director in direction.directorId and its words as the pitch, which the treatment treats as a promise. So starting a film does not change. Only the ideas themselves, and the optional true story, are new. Additive: /brief stays as it is for the installed app. Assumptions: the ideas are written in the reader's language; they know the person's people and places (JET-643) and the stretch being filmed; asking again gives three others; the text call is logged with a reason and paid for like /brief is today. Quality depends on the story writer request. JET-607's fallback until then, the top three directors with their one line, needs nothing new: GET /directors already sends it (JET-395).

## Plan

1. Write the contract in api-music-videos.md first, so web and mobile can build against it: what is sent, what comes back, what an app shows when it fails. 2. Revise JET-607 and JET-609 against it. 3. The route, using the angle call of the story writer. Kept per song, people and stretch, so opening the step again is instant and free. 4. The true story: an optional text on the project, passed to the ideas, the story and the treatment. Names of real people in it are cleaned before pictures, as today. 5. Tests, and mobileBuild19.contract.test.ts passes untouched.

## Reason

Without it the five-step journey cannot have its Story step.

## Related files

.coord/contracts/api-music-videos.md, src/pipeline/direction/briefV1.ts, src/pipeline/direction/scriptV1.ts, src/modules/musicVideo/musicVideo.routes.ts, src/models/MusicVideo.ts

## Acceptance criteria

For the three test songs the three ideas differ in kind, not only in place, and none would fit another song equally well (the dev reads them). A film started from an idea keeps to it. The installed app's requests answer exactly as before.

## Test steps

No app shows this yet (JET-607, JET-609), so it is a request sent by hand, signed in, to the local server.
1. POST /api/v1/music-videos/story-ideas with { "audioUrl": "<a song already read>" }. Three ideas of different kinds come back, each with its own director.
2. Send it again. The same three come back at once.
3. Send it with "again": true. Three others come back.
4. Send it with "trueStory": "<something that happened to you>". All three tell that story.

## Thread
2026-12-30T12:33:08+05:30 aquib N: created ticket, status: - -> open
2026-12-30T13:09:03+05:30 aquib N: Comes with JET-663, which no longer waits for hand marking: its rules are written. The contract can still be written first.
2026-12-30T13:12:12+05:30 aquib N: status: open -> approved
2026-12-30T16:24:02+05:30 aquib N: status: approved -> in_progress
2026-12-30T16:32:28+05:30 aquib N: linked decision D-175 (One story writer, always on, with no critic)
2026-12-30T16:32:51+05:30 aquib N: Built, not committed. Ideas took 11 to 32 s on four songs; a kept answer 1 ms. Films written from two ideas and one true story kept to them.
2026-12-30T16:33:42+05:30 aquib N: Committed in c314810, not pushed.
2026-12-30T16:33:42+05:30 aquib N: status: in_progress -> review
