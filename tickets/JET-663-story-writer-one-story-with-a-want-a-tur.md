---
id: JET-663
title: Story writer: one story with a want, a turn and a last picture, written from every line of the song
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: open
created: 2026-12-30T12:33:06+05:30
updated: 2026-12-30T12:33:06+05:30
decisions: 
---

## Request

Replace the switched-off writer with one that tells one story across the song, using the rules that come out of the three story rounds.

## Understanding

DO NOT START before the three story rounds are finished: the dev's marks become the rules. On 30 December the Heroine doc had no marks yet. A writer already exists (scriptV1.ts, JET-262) and is off (flags.render.scriptWriter, D-082): it lost 5 of 6 blind comparisons because it made up a new moment for every section, so the story kept restarting. It is replaced in place, not added beside. Where the plan of 26 December and today's code disagree: (a) The hero's one object that returns three times is today's motif, and a key thing (JET-623). It becomes one of the at most three props, not a new idea. But today's writer and shot list forbid objects in hands, except one small act with a key thing, so a story can only rest on an object that is seen, worn or used once in a shot. (b) Scenes run 8 to 15 seconds, while everything after the story works by section: places, lights, the story cards on the call sheet, 'change this part'. The writer writes scenes; each is filed under the section it is sung in and goes through the existing moments. The API keeps one card per section, which Iris uses today and JET-613 builds on. (c) Listing the pictures the story needs is built: it feeds the film's list of things and the picture set (JET-623, 648). (d) How shots start and end, and where people stand, is the scene plan's (JET-649). (e) The writer today is not told which stretch is being filmed; the treatment is. (f) The person's own people and places reach it already (JET-643). (g) Who sings, and to whom, is only used once lip sync is on (batch 8); until then nobody mouths words. (h) A film has 3 to 4 places, a few more when long: a story must fit that. No flag for a quality change once it wins: it is on, and the old way is deleted. D-082 is then replaced by a new decision.

## Plan

1. After round 3: write the agreed rules into this request, and the dev approves. 2. Song sheet for the writer: every line with its time, plain meaning, who sings it (JET-631) and how loud it is. The dev's 'what really happened' when given. 3. One call for the angle: eight ideas in a sentence, drop those that fit any song, keep three of different kinds. This is also what the three-ideas request sends to the apps. 4. One call for the story of the chosen idea: want, obstacle, choice that cannot be undone, last picture; scenes joined by 'so' or 'but'. 5. A separate critic reads it as someone who does not know the language, with the sound off. Two rounds at most. It replaces the treatment's self-review for the story part, so the time added stays small. 6. Scenes filed under sections and handed to the treatment through the existing fields. 7. Every call logged with its reason and priced (JET-602). 8. Compare with today on the three songs with scripts/rnd/storyAB.ts, and unlabelled with five readers.

## Reason

A story worth watching is what batch 7 is for. Today the story, places, light and clothes are all written in one answer.

## Related files

src/pipeline/direction/scriptV1.ts, src/pipeline/direction/treatmentV1.ts, src/pipeline/direction/treatmentReviewV1.ts, src/pipeline/direction/directV1.ts, src/pipeline/planning/shotListV1.ts, src/config/flags.ts, scripts/rnd/storyAB.ts

## Acceptance criteria

It wins on all three songs with 4 of 5 readers, unlabelled, against today's writer. The call sheet and story edits work as before in both apps, and the installed app is unaffected. Planning takes at most 30 seconds longer.

## Test steps

—

## Thread
2026-12-30T12:33:06+05:30 aquib N: created ticket, status: - -> open
