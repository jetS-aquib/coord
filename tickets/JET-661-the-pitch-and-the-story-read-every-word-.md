---
id: JET-661
title: The pitch and the story read every word of the song, not only the first lines
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-30T12:33:01+05:30
updated: 2026-12-30T13:22:34+05:30
decisions: 
---

## Request

Give the director's pitch and the treatment all the words of the song (or of the stretch being filmed), not a sample.

## Understanding

Checked in the code on 30 December. The treatment is sent at most 6 lines of each section (LINES_PER_SECTION_V1 in treatmentV1.ts) and the pitch only the first 12 lines of the whole song (SAMPLE_LINES_V1 in briefV1.ts, 'HOW IT OPENS'). So the sentence a person agrees to is written without the later verses, and a story can miss the line that changes everything. The shot list already sees every line under its own shot. The story writer (separate request) reads every line, but it is switched off and must wait for the story rounds; this helps today's films now, and gives round 2 a fair 'today' to compare with. Assumptions: words are cheap next to thinking, so no cap beyond a safety one; repeated choruses are sent once with a note, so the model does not weigh them double.

## Plan

1. Treatment: every line of each section inside the window; a chorus that repeats word for word is named, not sent again. 2. Pitch: the same words, by section, instead of the first 12 lines. Same trim rule as now. 3. Bump the treatment's version in skillsV1.ts and update the prompt snapshots. 4. Run old and new on three songs (Heroine, GmjHindi, Tu Mil Jaaye), text only, and read them side by side. Watch planning time and tokens. 5. No API change.

## Reason

Named as one of the biggest gaps in the plan. The 12-line limit in the pitch was found on 30 December.

## Related files

src/pipeline/direction/treatmentV1.ts, src/pipeline/direction/briefV1.ts, src/pipeline/direction/skillsV1.ts, src/pipeline/prompts/tests

## Acceptance criteria

A line from the last verse is in both prompts (test). With a trimmed song, only lines inside the stretch are. On three songs the new pitch and treatment are no worse, read side by side, and planning takes no more than a few seconds longer.

## Test steps

1. Restart the backend on 5006 if it has not reloaded.
2. In Iris open /music-video, pick a song with many verses, choose a director and read the pitch: it should fit the whole song, not only the opening.
3. Trim the song to its last part and pick a director again: the pitch should be about that part only.
4. Commit: 84a98e1 on feat/batch-6-understand-song.

## Thread
2026-12-30T12:33:01+05:30 aquib N: created ticket, status: - -> open
2026-12-30T12:37:47+05:30 aquib N: status: open -> approved
2026-12-30T13:17:16+05:30 aquib N: Built, not committed. Pitch and treatment now get every line inside the filmed stretch; a word-for-word repeat is named, not sent again. Three songs, two runs each: 35.2 s before, 36.9 s now, about 250 more tokens. Read side by side: no worse, not clearly better. Full tests: only the 2 known adminConsole failures.
2026-12-30T13:22:34+05:30 aquib N: status: approved -> in_progress
2026-12-30T13:22:34+05:30 aquib N: status: in_progress -> review
