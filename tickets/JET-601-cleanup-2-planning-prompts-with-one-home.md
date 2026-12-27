---
id: JET-601
title: Cleanup 2: planning prompts with one home per rule, directors hold taste only, trusted directors listed first
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-25T02:52:09+05:30
updated: 2026-12-27T20:22:08+05:30
decisions: 
---

## Request

Remove the contradictions and piled-up patches from the planning prompts, stop shared rules overruling directors, and list all directors with the ones we trust most first.

## Understanding

Clip prompts, QA asks and safety stay as they are; they are healthy. Known problems: genV2 swaps a mostly slow or locked camera list for orbits and whip pans (Mira, Kabir, Gauri; Rohan and house in part); "sings the line on camera" clashes with "nobody mouths the words" in 9 of 11 director voices; Gauri asks for diyas while treatment and review ban them; the word "terrace" adds crops and grass to rooftops; cliche lists live in about seven places; ticket ids are sent to the model. All 11 directors stay, with the same ids and card fields. Order assumption: the best match for the song stays first and pre-selected (defaultId unchanged), then our confidence order, which starts as Kabir, Dev, Mira, Gauri until the dev ranks them. Order is served by GET /directors, so apps need no update for it. Compatibility rule (dev's): additive only. The live TestFlight build and current Iris keep working unchanged: no route, field, director id or clip index changes meaning; new fields are optional and absent means today's behaviour; old plans still open, edit and undo. Code rules (dev's, 2026-12-26): simple code; a file opens with two or three lines saying what it does and why; a short JSDoc on each shared function; long history moves out of headers into requests; aim for under 400 lines a file; code sits in the folder of its layer; a split is its own commit that only moves code. Added after studying a creator's asset method: every reference picture sent to a model is labelled with one job (this face only, this place only). Sending more pictures per shot is separate, a later request. The new story writer is also separate; this only clears its way.

## Plan

1. Shot list prompt: resolve singing vs closed mouths, pass the motif it refers to, drop ticket ids.
2. Treatment and review: one shared cliche list with director exceptions; tell the reviewer who the director is.
3. Directors: move craft rules out of the voices; a deliberately slow director keeps slow moves.
4. Stills: one source for the lens, no repeated rules.
5. Fix the scenery word matching.
6. Confidence rank as an optional field in the directorSpecs bundle, used by rankDirectorsV1.
7. Remove dead prompt functions and finished experiment switches.
8. Plan-only comparison before and after on three songs (Google credits).
9. One job per reference picture, in the stills and clip prompts, same wording everywhere.
10. Split shotListV1 (844 lines), directorsV1 (715), treatmentV1 (690), stillsV1 (714) and renderPromptsV1 (605) by job: what is asked, how the answer is read, the data. Moves first, wording changes after, in separate commits.

## Reason

These prompts feed the story writer, cinematographer and editor we add next.

## Related files

src/pipeline/planning/shotListV1.ts, src/pipeline/direction/treatmentV1.ts, src/pipeline/direction/directorsV1.ts, src/pipeline/direction/directorSpecsV1.ts, src/pipeline/prompts/renderPromptsV1.ts, src/pipeline/planning/cinematographyV1.ts, src/config/flags.ts, docs/directors-and-qa.md

## Acceptance criteria

Kabir's plan keeps locked-off shots; Gauri may use diyas; a city rooftop gets no crops; no ticket id reaches a model; GET /directors returns all 11 with the same ids and fields; readers do not prefer the old plans on the three songs. Depends on JET-600. The move-only commits change no prompt snapshot; every reference picture in a snapshot has exactly one job.

## Test steps

1. In local Iris, open the director list with no song chosen: Kabir, Dev, Mira, Gauri come first, and all 11 are there. With a song, its best match is first.
2. Plan the same song with Kabir: the camera is locked off or barely pushes in, with no orbits or whip pans.
3. Plan it with Gauri: lamps and marigolds may appear. On a city rooftop, no crops or grass appear.
4. Make a short Draft film with one person and stop at the stills (uses credits): the face matches, no split screens or lettering, and an evening shot looks like evening.
5. Open a film made before this change and undo or edit a shot: it works as before.

## Thread
2026-12-25T02:52:09+05:30 aquib N: created ticket, status: - -> open
2026-12-26T15:02:40+05:30 aquib N: Revised 2026-12-26 after the dev's feedback on the plan, before approval: adds one job per reference picture and splitting the large prompt files.
2026-12-27T19:38:11+05:30 aquib N: status: open -> approved
2026-12-27T19:44:05+05:30 aquib N: Split done first, as planned: five large files are now 23, code unchanged. The long history that sat in their headers is in git at 97478e1 (git show 97478e1:src/pipeline/planning/shotListV1.ts, and the same for directorsV1, treatmentV1, stillsV1, renderPromptsV1).
2026-12-27T19:46:44+05:30 aquib N: Order after the first four, used unless the dev says otherwise: Neel, Rohan, Zoya, Jassi, Ira, Kian, Suraj.
2026-12-27T20:10:47+05:30 aquib N: Plan comparison, 3 songs x every director (36 plans a side): score 6.73 now against 6.79 and 6.82 for two runs of the old code, so no difference beyond normal spread. Kabir: orbits, handheld and whip pans before, only locked-off shots and slow pushes now. The first run scored lower (6.35) and showed that the merged cliche list had lost 'a jump, leap or fall'; restored, with a test. The score is a word count, not a reader's opinion: the dev still has to read the plans.
2026-12-27T20:22:08+05:30 aquib N: status: approved -> in_progress
2026-12-27T20:22:08+05:30 aquib N: status: in_progress -> review
