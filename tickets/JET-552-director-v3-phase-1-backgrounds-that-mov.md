---
id: JET-552
title: Director v3 phase 1: backgrounds that move (water, clouds, leaves) and outfit changes that actually happen
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-16T18:08:16+05:30
updated: 2026-12-16T18:17:30+05:30
decisions: 
---

## Request

Make the world behind the people move like real footage, and make per-act outfit changes reach stills and clips.

## Understanding

Audit of Heroine render mvr_1797339797036_bc902253: clip prompts never mention environmental motion (0 cloud, 0 water in 34 sent prompts; pinned path keeps only the shot line renderPromptsV1.ts:327, start-only drops Location :430-432, re-render drops even the shot line renderOrchestratorV1.ts:4153). 12 in-place shots end on a closing still told 'same background' (renderPromptsV1.ts:420-422) and Omni is told to match both frames precisely (omniVideoService.ts:77-80), so clouds/water freeze (sky band of shot 21 moves 3/255 in 5s). All 5 places used one plate URL. Separately castForSectionV1 only swaps ', wearing X' but JET-540 identity lines say '; Wears X', so it appends a contradictory sentence and the act outfit never shows (9 wardrobe QA fails were real). Assumption: no flag (D-134); the motion line is chosen from words in the place/time/weather, not a new LLM call.

## Plan

1. environmentMotionV1(place,time,weather): one line of what moves behind the people; appended on pinned, start-only and re-render clip prompts (re-render keeps the shot line).
2. Closing-still edit prompt lets the world move on; Omni pin instruction pins people/pose/composition, not sky and water.
3. One plate per look-bible place; the uploaded photo only for the place it shows.
4. castForSectionV1 replaces the Wears clause; test on the JET-540 format.
5. Clip QA backgroundMotion (background-band frame difference, people masked), calibrated on Heroine shots, reshoot within budget.
6. Re-film Heroine shots 21/23/26 and compare side by side.

## Reason

—

## Related files

src/services/render/renderPromptsV1.ts, cinematographyV1.ts, lookBibleV1.ts, renderOrchestratorV1.ts, src/services/ai/omniVideoService.ts, clipQaV1.ts, clipCheckV1.ts

## Acceptance criteria

Re-filmed shots show drifting clouds / flowing water / moving foliage where the place has them; act-2 shots wear the act-2 outfit; tests cover all three prompt paths and the Wears swap.

## Test steps

—

## Thread
2026-12-16T18:08:16+05:30 aquib N: created ticket, status: - -> open
2026-12-16T18:17:30+05:30 aquib N: status: open -> approved
2026-12-16T18:24:17+05:30 aquib N: Built (uncommitted): environmentMotionV1 line on every clip path incl. seam retakes (which now keep the shot line); closing-still edit + PIN_FRAMES_INSTRUCTION let clouds/water/leaves move; a place photo is used for ONE place, other spots of it drawn with the photo as reference; castForSectionV1 swaps the '; Wears' outfit text; clip QA 'frozen' = top-band grey diff < 6/255 on places with sky/water/plants (Heroine: 11 shots 1.0-4.6, rest 11+), reshot within budget, never dropped from the cut. Tests: render suite 550 pass; full suite has the same 13 PostHog env failures as before the change. Left: re-film Heroine 21/23/26 (Iris has no re-film UI; needs a paid run, asked the user).
2026-12-16T18:35:06+05:30 aquib N: Re-film of Heroine 21/23/26 done (edit_3691e444): reusing old stills, 21 stayed frozen (0.6/255; frozen check fired, reshoot no better), 23 3.1->4.9, 26 moving as before; wardrobe still act-1 because stills are old. Full proof deferred by the user to a whole end-to-end test once all Director v3 batches land. TestFlight app checked: no route/response change; app never reads clip QA kinds.
