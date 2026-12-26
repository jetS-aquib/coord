---
id: JET-621
title: Use the same words as Iris on a film's bill
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: review
created: 2026-12-26T21:15:52+05:30
updated: 2026-12-26T23:09:59+05:30
decisions: 
---

## Request

Make the names of the lines on a finished film's bill match Iris.

## Understanding

Only the names in KIND_NAMES in src/lib/credit-fit.ts change; no numbers and no layout. Iris's names are in apps/iris/lib/music-studio/bill.ts (KINDS). Mobile says 'scene' where Iris says 'shot' across the whole app, so I assume the two redo lines keep 'Scenes'. Mobile also joins song and lyrics into one line, 'Song and lyrics', where Iris shows two; I assume they become two lines, as on Iris.

## Plan

1. film_first_take: 'Filming your scenes' (Iris: 'Filming your shots'). 2. checks: 'Quality checks'. 3. stitch: 'Cutting it together'. 4. song: 'Listening to the song'; lyrics: 'Lyrics'. 5. Leave the other names as they are. 6. Update the tests.

## Reason

JET-618 and JET-619 were built side by side and chose different words for the same work. Web and mobile should read the same.

## Related files

src/lib/credit-fit.ts and its test

## Acceptance criteria

The same film shows the same line names in both apps, apart from scene/shot. The amounts are unchanged and still add up.

## Test steps

1. Run the app against the backend branch feat/batch-3-money-and-logs and open a finished film whose credits have settled.
2. Under "How did it turn out?", tap See details.
3. The lines use these names where that work happened: Filming your scenes, Scenes we filmed again, Scenes you asked to film again, Quality checks, Listening to the song, Lyrics, Cutting it together.
4. Open the same film in Iris and compare. The names match, except that Iris says shots where mobile says scenes.
5. The amounts are the same as before and still add up to the total charged.

## Thread
2026-12-26T21:15:52+05:30 aquib N: created ticket, status: - -> open
2026-12-26T21:22:25+05:30 aquib N: status: open -> approved
2026-12-26T23:09:59+05:30 aquib N: status: approved -> in_progress
2026-12-26T23:09:59+05:30 aquib N: status: in_progress -> review
