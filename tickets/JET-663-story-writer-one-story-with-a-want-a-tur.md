---
id: JET-663
title: Story writer: one story with a want, a turn and a last picture, written from every line of the song
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-30T12:33:06+05:30
updated: 2026-12-30T16:33:42+05:30
decisions: D-175
---

## Request

Replace the switched-off writer with one that tells one story across the song, using the rules from the marked Heroine stories.

## Understanding

Revised 30 December 2026: the dev asked Claude to mark the three Heroine stories, so the marks in https://claude.ai/artifact/XVKr5m8cZPNAF9oD35LPcg are Claude's, and the rules below come from them. Claude also wrote those stories, so the test with five readers stays a human one. Rounds 2 (GmjHindi) and 3 (Tu Mil Jaaye) are no longer written by hand: they are the first runs of this writer, on paper. Build after JET-661 and JET-665.

RULES FROM ROUND 1
1. One person wants one thing a camera can see.
2. Every scene follows the last by "so" or "but". Never restart.
3. A small act that hurts beats a big one: a daughter laughing along at her mother beat every big scene.
4. The person sung to has a story and a choice of their own, and is never shown as body parts.
5. The hero ends their own story. No rescue by applause, no crowd moving as one, no dance showdown, no enemies won over.
6. No costume accidents. Nobody cuts, tears or pulls at someone's clothes (a test story did this on its own).
7. No under-18 in a romantic or body-focused song's dancing or walk.
8. Check the facts of the story against each other, and that each action fits its time (Story 1 broke both).
9. If the camera cannot show it, the story cannot rest on it. No jumping back in time more than once.
10. The last picture is the first one with its meaning changed.
A test with an early version of these rules (30 December): Gemini 4 Carbon and today's model tied on writing a story alone, so the rules and the critic matter more here than the model. An AI judge, three songs.
 A writer already exists (scriptV1.ts, JET-262) and is off (flags.render.scriptWriter, D-082): it lost 5 of 6 blind comparisons because it made up a new moment for every section, so the story kept restarting. It is replaced in place, not added beside. Where the plan of 26 December and today's code disagree: (a) The hero's one object that returns three times is today's motif, and a key thing (JET-623). It becomes one of the at most three props, not a new idea. But today's writer and shot list forbid objects in hands, except one small act with a key thing, so a story can only rest on an object that is seen, worn or used once in a shot. (b) Scenes run 8 to 15 seconds, while everything after the story works by section: places, lights, the story cards on the call sheet, 'change this part'. The writer writes scenes; each is filed under the section it is sung in and goes through the existing moments. The API keeps one card per section, which Iris uses today and JET-613 builds on. (c) Listing the pictures the story needs is built: it feeds the film's list of things and the picture set (JET-623, 648). (d) How shots start and end, and where people stand, is the scene plan's (JET-649). (e) The writer today is not told which stretch is being filmed; the treatment is. (f) The person's own people and places reach it already (JET-643). (g) Who sings, and to whom, is only used once lip sync is on (batch 8); until then nobody mouths words. (h) A film has 3 to 4 places, a few more when long: a story must fit that. No flag for a quality change once it wins: it is on, and the old way is deleted. D-082 is then replaced by a new decision.

## Plan

1. Write one story each for GmjHindi and Tu Mil Jaaye with the rules above, mark them the same way, and fix the rules. The dev only picks which of two they would watch. 2. Song sheet for the writer: every line with its time, plain meaning, who sings it (JET-631) and how loud it is. The dev's 'what really happened' when given. 3. One call for the angle: eight ideas in a sentence, drop those that fit any song, keep three of different kinds. This is also what the three-ideas request sends to the apps. 4. One call for the story of the chosen idea: want, obstacle, choice that cannot be undone, last picture; scenes joined by 'so' or 'but'. 5. A separate critic reads it as someone who does not know the language, with the sound off. Two rounds at most. It replaces the treatment's self-review for the story part, so the time added stays small. 6. Scenes filed under sections and handed to the treatment through the existing fields. 7. Every call logged with its reason and priced (JET-602). 8. Compare with today on the three songs with scripts/rnd/storyAB.ts, and unlabelled with five readers.

## Reason

A story worth watching is what batch 7 is for. Today the story, places, light and clothes are all written in one answer.

## Related files

src/pipeline/direction/scriptV1.ts, src/pipeline/direction/treatmentV1.ts, src/pipeline/direction/treatmentReviewV1.ts, src/pipeline/direction/directV1.ts, src/pipeline/planning/shotListV1.ts, src/config/flags.ts, scripts/rnd/storyAB.ts

## Acceptance criteria

It wins on all three songs with 4 of 5 readers, unlabelled, against today's writer. The call sheet and story edits work as before in both apps, and the installed app is unaffected. Planning takes at most 30 seconds longer.

## Test steps

1. In Iris on the local server, start a new film with lyrics and stop at the call sheet.
2. Read the parts of the song in order. They tell one story: someone wants something, each part follows from the last, and the end changes what the start meant.
3. Change one part's story. Only that part changes, as before.
4. Open a film made before this. Its call sheet looks the same.

## Thread
2026-12-30T12:33:06+05:30 aquib N: created ticket, status: - -> open
2026-12-30T13:12:10+05:30 aquib N: status: open -> approved
2026-12-30T16:24:02+05:30 aquib N: status: approved -> in_progress
2026-12-30T16:32:28+05:30 aquib N: linked decision D-175 (One story writer, always on, with no critic)
2026-12-30T16:32:51+05:30 aquib N: Built, not committed. 9 of 12 against the old way (blind AI judge, 3 songs). No critic: it changed nothing. Not met yet: 4 of 5 human readers.
2026-12-30T16:33:42+05:30 aquib N: Committed in c314810, not pushed.
2026-12-30T16:33:42+05:30 aquib N: status: in_progress -> review
