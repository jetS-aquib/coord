---
id: JET-665
title: Plan films on Gemini 4 Carbon: the treatment and the shot list
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-30T13:08:30+05:30
updated: 2026-12-30T13:56:53+05:30
decisions: D-172
---

## Request

Move the two calls that write the film's plan to a stronger text model, and name the model that really answers the others.

## Understanding

Every planning call asks for gemini-3.5-flash. Google retired it and answers with gemini-3.6-flash (checked by a real call on 30 December 2026). Test that day: today's treatment and shot list on three songs, two runs each, compared blind in both orders by gemini-3.1-pro-preview. Against today: Carbon LOW won 11 of 12, 36.6 to 28.3 of 50, 0.16 dollars a plan against 0.05; Carbon MEDIUM 11 of 12 but about twice as slow a call; Neon MEDIUM 11 of 12, 0.38; Helium HIGH 9 of 12; 3.8 Flash HIGH 9 of 12 and very slow; today's model thinking harder (HIGH) lost 9 of 12. Costs use the prices from 1 January. On Heroine run alone, planning took 62 s on Carbon LOW against 26 s. LIMITS: the judge is an AI from the same company, three songs, no person has read them, no film was made. Writing a story alone, with new rules, Carbon LOW only tied (5 won, 7 lost), so this does not replace JET-663. NOT TESTED: the scene plan (planScenesV1), which shares the step render.shotList and asks for MEDIUM thinking, so it moves too and could be slow; the pitch. Assumption: about 36 s more planning is acceptable; JET-663's limit of 30 s more is counted from after this. Our logs still price these calls as 3.5 Flash (1.50 in, 9 out), while 3.6 Flash is 0.75 and 3.75 until 1 January 2027, then 1.50 and 7.50; whether Google bills the rerouted calls at 3.6 prices is to be checked. Other companies' models score higher on a public creative writing test, but need a new adapter and are not covered by Google credits: not now.

## Plan

1. Do JET-661 first, then rerun the comparison, because the treatment will read more words. 2. Try planScenesV1 on Carbon LOW and MEDIUM against today; if slow or no better, give it its own step so it stays where it is. Try the pitch too. 3. Prices for gemini-4-carbon (4 in, 20 out) and gemini-4-neon. 4. Carbon for render.treatment and render.shotList in the catalog, thinking LOW. If a call fails or takes over 90 s, today's model answers. 5. The other text steps name gemini-3.6-flash, the model that already answers them; key flash-3.5 stays valid for the apps. 6. New catalog version on the local server only; staging needs its own yes. 7. A decision record. 8. The dev reads three pairs, unlabelled, before it goes live.

## Reason

The plan decides what the film is. It is the cheapest place to buy quality: about 11 cents a film.

## Related files

src/config/aiModels.ts, src/services/models/catalogSeedV1.ts, src/services/models/stepsV1.ts, src/utils/tokenLogger.ts, src/config/flags.ts, scripts/rnd/storyAB.ts

## Acceptance criteria

On three songs the new plans win at least 9 of 12 blind comparisons after JET-661, and the dev prefers at least 2 of 3 unlabelled. Planning takes at most 45 s longer. Every call is logged with the model that answered and its right price. A Carbon failure still gives a plan. The installed app's requests answer as before.

## Test steps

On the local server (catalog with Carbon is live there; staging is not changed).

1. Start a new film in Iris and pick a director. The pitch comes in about 15 seconds and names things from the song's own words.
2. Go on to the plan. Planning takes about 40 seconds longer than before.
3. Read the story and the shots: one story, tied to this song, with things that come back.
4. In the music admin, open the newest usage rows: the pitch, the treatment and the shot list say gemini-4-carbon; the scene plan, the script and the safety pass say gemini-3.6-flash.
5. In the installed app, start a film as usual: nothing looks different.

## Thread
2026-12-30T13:08:30+05:30 aquib N: created ticket, status: - -> open
2026-12-30T13:12:15+05:30 aquib N: status: open -> approved
2026-12-30T13:56:53+05:30 aquib N: linked decision D-172 (Films are planned on Gemini 4 Carbon; the scene plan and the rest stay on Gemini 3.6 Flash)
2026-12-30T13:56:53+05:30 aquib N: status: approved -> in_progress
2026-12-30T13:56:53+05:30 aquib N: status: in_progress -> review
