---
id: JET-647
title: Model hygiene: onboard Nano Banana 3 from the admin console, with its price, and draw every picture on it
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-29T13:57:51+05:30
updated: 2026-12-29T15:10:26+05:30
decisions: D-166
---

## Request

Use Google's newest image model, gemini-nano-banana-3, for all our pictures. Add it, set its price and make it live through the admin console, not by hard-coding it.

## Understanding

All pictures means film stills, cast portraits, places and the picture maker, on demo, standard and hero, at 1K. The admin can already add an image model, price it and make it live, and costs already read a new model's price from there. Assumed: the admin's step is one form entry by a person, so I prepare the exact values and the person presses Make live. Done on the local server on 29 December, with the dev signed in: catalog v3 adds the model at 1.50 dollars in and 30 dollars out per million tokens, and makes it the picture model for demo, standard and hero. The next 29 pictures were drawn on it with nothing hard-coded. Staging is not changed. Two gaps: the admin's Test button skips image models; and Google bills thinking at 7.50 dollars while we have one output price, so we log thinking at the picture price of 30. We logged about 0.09 dollars a picture; the real cost is about 0.05. The price shown before a film leaves thinking out and says 0.034. Quality check so far: 2 people, 3 shots each, one train setting. Google's page lists 1K at 0.0336 dollars a picture (2K 0.0504), the same as today's Lite and half of today's standard and hero model. This would replace decision D-136.

## Plan

1. Read the official input, output and thinking prices again and write the exact admin entry: id, google-genai adapter, capabilities (reference images, edit), prices, label.
2. Let the admin Test button draw one small picture for an image model, only when asked for by name, and show its cost (about 0.04 dollars).
3. Add an optional thinking price to a catalog model and use it in the logged cost, so people are not charged about 80% too much. Count the usual thinking and input in the price shown before a film. Tests first. Must land before this model goes live on staging.
4. Done locally (v3, model and picture price). Save a v4 with the thinking price once step 3 is in. Lite stays allowed as the way back.
5. Compare 3 songs' stills, old and new, plus pictures made in the picture maker. Google credits only.
6. Record the decision that replaces D-136, and write the staging steps: enter, test, make live, roll back.

## Reason

The dev chose the newest model after a side by side. It follows the shot better and costs the same as our cheapest model. New models should be onboarded as data, not code.

## Related files

src/modules/models/modelsAdmin.routes.ts, src/services/models/catalogV1.ts, src/services/models/catalogSeedV1.ts, src/utils/tokenLogger.ts, src/pipeline/run/renderCostV1.ts

## Acceptance criteria

The model is added, priced, tested and made live from the admin with no code naming it. A film's stills and the picture maker's pictures are logged on it at Google's price. Making the older version live puts everything back. Films already running keep the model they started with.

## Test steps
1. Admin, Models, open v3 in the editor. On gemini-nano-banana-3 add "thinkingPer1M": 7.5 to its pricing. Save: it becomes v4.
2. On v4, tick render.still and gemini-nano-banana-3, then press Test. It says "Drew one 1K picture for" about $0.04.
3. Run the test again with no model ticked: the image models say Skipped, and nothing is drawn.
4. Make v4 live, draw a picture in the picture maker, and open Models, Usage: the new picture is about $0.05, not $0.08.
5. To go back, make v3 or v2 live.
Staging, after this code is deployed: add the model with its three prices, test it, then make it live. An older build silently drops the thinking price, so deploy first.

## Thread
2026-12-29T13:57:51+05:30 aquib N: created ticket, status: - -> open
2026-12-29T14:14:37+05:30 aquib N: Revised before approval: the model is live on the local server only. Our log prices its thinking tokens at the picture rate, about 0.09 dollars logged against about 0.05 real, so step 3 must land before staging.
2026-12-29T15:05:35+05:30 aquib N: status: open -> approved
2026-12-29T15:10:02+05:30 aquib N: Built, not committed: optional thinking price, used in the logged cost and in the price shown first; the Test button draws one picture when the model is ticked. A real one cost 0.0368 dollars. Step 5 (three songs' stills, old and new) moves to JET-648, which films three songs old against new anyway.
2026-12-29T15:10:25+05:30 aquib N: linked decision D-166 (Every picture draws on Nano Banana 3, on every quality)
2026-12-29T15:10:26+05:30 aquib N: status: approved -> in_progress
2026-12-29T15:10:26+05:30 aquib N: status: in_progress -> review — Built and tested, not committed. v4 with the thinking price is for the dev to save and make live.
