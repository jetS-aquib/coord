---
id: JET-655
title: Place pictures: the close view of an open place invents a wall and a window
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-29T18:48:59+05:30
updated: 2026-12-30T11:58:34+05:30
decisions: 
---

## Request

Draw the close (detail) view of a place from what that place really has. An open field, valley, beach or road gets its own plants, ground, stones or tree close up, never a wall, window, seat or shelf that is not in the photo or the wide view.

## Understanding

Found on 2026-12-29 in the People step of the Heroine test film (set made_c3e7862d-a866-4895-8898-0582dd2b7beb, local). The photo is a mustard field in a mountain valley. The wide, looking-back and main-spot views fit it. The close view shows a ruined stone wall with a wooden window frame that is in neither the photo nor the wide view. Cause, read in the code: VIEW_TEXT_V1.detail in locationSheetV1.ts always asks for 'one stretch of wall, window, seat or shelf', so an outdoor place is told to have one. The reverse view has a milder form of the same thing ('other walls, other objects'), and the wide view asks for 'walls'. The picture check did not stop it: the detail view is checked against the place's name and size, not against the wide view. It matters because sheetViewForShotV1 gives the detail view to every close and medium close shot, so the made-up wall would stand behind the singer. Seen once so far; I expect it for most open places but have not measured that. Assumptions: indoor and street places keep today's words and results; the reverse view may still show new things, because it looks at a side the photo never showed, but not a kind of building the place does not have.

## Plan

1. Test first: the words for the detail view of an open place do not ask for a wall, window, seat or shelf. 2. Reword the detail view, and the wall words in the wide and reverse views, so they name only what is in the reference picture: a wall or window where there is one, otherwise the plants, ground, stones or tree behind a person seen chest-up. One wording for every place, with no indoor/outdoor switch, if it holds in step 4. 3. Look at whether the picture check can compare the detail view with the wide view and redraw once when a new building appears. Add it only if step 4 shows the words are not enough. 4. Draw the detail view before and after for about six places (field, beach, road, courtyard, room, street) with Google credits and compare by eye. 5. No change to the API, the view names or the price.

## Reason

Close shots are drawn against this view, so one invented wall repeats through a whole film and the place stops matching the person's own photo.

## Related files

src/pipeline/casting/locationSheetV1.ts,src/pipeline/casting/tests/locationSheetV1.test.ts

## Acceptance criteria

The valley photo gives a close view with only things found in the photo or the wide view. The three open places in the comparison show no invented building, and the courtyard, room and street are no worse than before. Existing sets are not redrawn.

## Test steps

1. In Iris, open /music-video, go to the People step and add a photo of an open place (a field, a beach).
2. Make its full set and look at the close view: it shows something from the photo, such as its tree or rock, never a house, wall or window that is not there.
3. Do the same with a photo of a room: its close view still shows the room's own window, desk or wall.

## Thread
2026-12-29T18:48:59+05:30 aquib N: created ticket, status: - -> open
2026-12-29T18:49:25+05:30 aquib N: Checked after filing: the same words draw the places we make for every film (filmSetsV1, JET-648) and the library places (drawSheetV1), not only a person's photo. So the fix covers all three, and the before and after comparison should include one place made for a film. Until this is built, the workaround on a photo set is 'Change something' on the close view, or 'Use just my photo'.
2026-12-29T18:49:49+05:30 aquib N: status: open -> approved
2026-12-29T18:56:59+05:30 aquib N: status: approved -> in_progress — Built, not committed. Wide, reverse and detail reworded; one wording for every place, no extra check needed. Drawn before and after with the real model: the valley close view was a stone house 3 of 3 times before, its own tree 3 of 3 now. Also road, forest, hilltop, beach, courtyard, room, street: nothing invented seen in the new ones, indoor ones no worse. tsc clean; 36 prompt snapshots updated, only the reworded lines changed.
2026-12-30T11:58:34+05:30 aquib N: status: in_progress -> review
