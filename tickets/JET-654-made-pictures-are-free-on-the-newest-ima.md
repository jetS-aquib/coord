---
id: JET-654
title: Made pictures are free on the newest image model
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-29T18:22:00+05:30
updated: 2026-12-29T18:32:08+05:30
decisions: 
---

## Request

Charge for a made picture when its model has no row in the price table, at the same price the film quote uses.

## Understanding

Found while checking why Iris shows 0 credits for a real person's set (JET-644). Not meant: picturePriceV1 looks up the image model in the rate card. gemini-nano-banana-3 (JET-647) was added from the admin, so rate card v1 has no row for it. The madePicture row carries no cost to fall back on, so meterRowV1 gives 0, and both the shown price and the charge are 0. It affects every made picture on a model added from the admin, not only a real person's. Films are not free: their stills fall back to the call's real cost, and the quote to pricePerImageV1. Checked on the local database only; staging does not have this model. Assumption: use pricePerImageV1, as the film quote does, and leave models that have a row at their price. Until the thinking price (7.5) is saved in the admin, that gives 3.36 credits a picture before rounding, while a picture really costs about 5.

## Plan

1. Test first: an image model with no price row gives a price above 0, and the charge equals the price shown. 2. meterRowV1: an image row with no price row and no cost of its own uses pricePerImageV1. No made-up cost is written to the log, so the cost reports do not count a picture twice. 3. Check the price of a real person's set on the local server, without drawing.

## Reason

Anyone could draw picture sets for nothing, and Iris would tell them it is free.

## Related files

src/modules/billing/meterV1.ts,src/modules/billing/picturePriceV1.ts

## Acceptance criteria

GET /pictures/price for a face with ownFace=true gives credits above 0 on the newest image model, the charge is the same number, and models with a price row cost what they did.

## Test steps

1. In Iris, open /music-video, go to the People step and add a photo of a person.
2. The "Make the full set" button shows about 12 credits (4 a picture), not free.
3. Press it. The wallet goes down by the number shown.
4. Pictures on an older model, which has a price row, cost the same as before.

## Thread
2026-12-29T18:22:00+05:30 aquib N: created ticket, status: - -> open
2026-12-29T18:24:09+05:30 aquib N: status: open -> approved
2026-12-29T18:27:35+05:30 aquib N: Built, not committed. Changed from the plan: the fallback price sits on the made-picture row itself (metadata.listUsd), not on every image row, so an image call logged at zero cost is still not charged. Real local price: 4 credits a picture, 12 for a real person's set.
2026-12-29T18:32:08+05:30 aquib N: status: approved -> in_progress
2026-12-29T18:32:08+05:30 aquib N: status: in_progress -> review
