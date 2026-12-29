---
id: JET-647
title: Model hygiene: onboard Nano Banana 3 from the admin console, with its price, and draw every picture on it
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: open
created: 2026-12-29T13:57:51+05:30
updated: 2026-12-29T13:57:51+05:30
decisions: 
---

## Request

Use Google's newest image model, gemini-nano-banana-3, for all our pictures. Add it, set its price and make it live through the admin console, not by hard-coding it.

## Understanding

All pictures means film stills, cast portraits, places and the picture maker, on demo, standard and hero, at 1K. The admin can already add an image model, price it and make it live, and costs already read a new model's price from there. Assumed: the admin's step is one form entry by a person, so I prepare the exact values and the person presses Make live. Two gaps found: the admin's Test button skips image models, so nobody can check one before it is live; and it is not checked that thinking tokens, which this model bills, are counted in the cost we log. Quality check so far: 2 people, 3 shots each, one train setting. Google's page lists 1K at 0.0336 dollars a picture (2K 0.0504), the same as today's Lite and half of today's standard and hero model. This would replace decision D-136.

## Plan

1. Read the official input, output and thinking prices again and write the exact admin entry: id, google-genai adapter, capabilities (reference images, edit), prices, label.
2. Let the admin Test button draw one small picture for an image model, only when asked for by name, and show its cost (about 0.04 dollars).
3. Check that input, picture and thinking tokens are all in the logged cost and in the price shown before a film; fix if not. Tests first.
4. Enter it in the admin on the local server: default for stills, and for standard and hero. Lite stays allowed as the way back.
5. Compare 3 songs' stills, old and new, plus pictures made in the picture maker. Google credits only.
6. Record the decision that replaces D-136, and write the staging steps: enter, test, make live, roll back.

## Reason

The dev chose the newest model after a side by side. It follows the shot better and costs the same as our cheapest model. New models should be onboarded as data, not code.

## Related files

src/modules/models/modelsAdmin.routes.ts, src/services/models/catalogV1.ts, src/services/models/catalogSeedV1.ts, src/utils/tokenLogger.ts, src/pipeline/run/renderCostV1.ts

## Acceptance criteria

The model is added, priced, tested and made live from the admin with no code naming it. A film's stills and the picture maker's pictures are logged on it at Google's price. Making the older version live puts everything back. Films already running keep the model they started with.

## Test steps

—

## Thread
2026-12-29T13:57:51+05:30 aquib N: created ticket, status: - -> open
