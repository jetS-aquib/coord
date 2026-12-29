---
id: JET-648
title: Draw the full picture set for every film: cast, key props, crowd and places
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-29T14:35:10+05:30
updated: 2026-12-29T15:05:38+05:30
decisions: 
---

## Request

Every film gets detailed pictures of its main people, key objects, crowd, vehicles, places and roads, without the person having to make them.

## Understanding

Today a person in a film gets one portrait, a drawn place one view, props and crowds words only. The picture maker already makes the right sets, so this calls it for the film and draws nothing the person already brought or made. Their own and library pictures always win. Two faults found: a prop or crowd picture is attached only when the shot's action says its noun, so the crowd was in 0 shots; and the drawn 'reverse' view often comes back as a near mirror of the wide one. Assumed: main cast only (up to 3), up to 3 props, 1 crowd, and up to 4 views per place, all on Nano Banana 3. About 25 more pictures, about 1.25 dollars a film at the real price; the price shown first must include it. Additive to the API.

## Plan

1. After the story is set, make the missing sets with the picture maker: person front, side, back; prop front, side; crowd; place wide, reverse, spot, detail.
2. Each shot lists the people, props and crowd it shows, and pictures follow that list, not a word match.
3. Drop a second view that is nearly the same picture as the first, or its mirror.
4. Put the pictures in the film's list, so the cards in Iris and mobile show them. Check both apps read them; file a request if not.
5. Count them in the price shown first, and fall back to today's way for any that fail.
6. Tests first, then three songs old against new.

## Reason

Blind test on 29 December, 6 scenes, 3 takes each way, Omni, marked by the agent only: no mistake in 10 of 18 clips against 3 of 18 today, bad mistakes in 3 against 7. The dev has still to mark them. Today's bad clips were mostly wrong clothes and shoes: a film we cast has one portrait and the clothes only in words. Better pictures also won the JET-624 test.

## Related files

src/pipeline/casting/platesV1.ts, pictureMakerV1.ts, filmItemsV1.ts, shotPicturesV1.ts, locationSheetV1.ts, src/pipeline/run/renderCostV1.ts

## Acceptance criteria

A film started from only a song has every picture above. The same clothes and shoes in every shot of three test films. A crowd or prop picture reaches every shot that shows it. The price shown first matches the charge.

## Test steps

—

## Thread
2026-12-29T14:35:10+05:30 aquib N: created ticket, status: - -> open
2026-12-29T15:05:38+05:30 aquib N: status: open -> approved
2026-12-29T15:10:02+05:30 aquib N: The dev's own blind marks, 29 December: the new way had no mistake in 8 of 18 clips against 3 today, and bad mistakes in 5 against 9. Better: train, car, book, market. Forest by night: no difference. Forest by day: worse (0 good of 3, against 2 of 3 today).
