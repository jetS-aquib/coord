---
id: JET-672
title: Keep people with their own photo out of the reference sheet, and check clips against the real pictures
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-31T02:20:50+05:30
updated: 2026-12-31T02:21:07+05:30
decisions: 
---

## Request

The reference sheet (sprite) must not show an invented version of someone who uploaded their photo. The cast card shows the upload, and the clip check compares with the real pictures.

## Understanding

The sheet is drawn from words only and never gets the uploads, so an uploaded man came out with long hair (mvr_1797509899557_8e64e27d). It is not sent to the video model. It is shown on the working screen, a portrait is drawn from it for the cast card, and the clip check compares people with it. D-159 says a real face is never redrawn. Assumed: made-up people keep the sheet, since their portraits are drawn from it.

## Plan

1. Draw the sheet for people without a photo only; no sheet when everyone has one. 2. No drawn portrait for someone with a photo; the cast card shows the photo. 3. The clip check compares with the shot's own face and outfit pictures, and with the sheet only when there are none. 4. Price and tests. API stays the same shape.

## Reason

People see a stranger where they uploaded themselves, and the clip check marks right people as wrong.

## Related files

src/pipeline/casting/platesV1.ts, src/pipeline/qa/clipCheckV1.ts, src/pipeline/qa/verifyV1.ts, src/pipeline/planning/callSheetV1.ts, src/pipeline/run/renderCostV1.ts

## Acceptance criteria

A film with an uploaded face shows no drawn copy of that person anywhere, and its clips are checked against the upload. A film with no uploads is unchanged except for what its clips are checked against.

## Test steps

—

## Thread
2026-12-31T02:20:50+05:30 aquib N: created ticket, status: - -> open
2026-12-31T02:21:07+05:30 aquib N: status: open -> approved
