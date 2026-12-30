---
id: JET-608
title: Mobile: show every director in our order, and the model and lip-sync choice, matching Iris
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: approved
created: 2026-12-25T02:52:23+05:30
updated: 2026-12-30T13:40:33+05:30
decisions: D-156
---

## Request

Bring mobile level with Iris on directors and lip sync, after the Iris change (JET-606).

## Understanding

Checked 2026-12-30: still true in the code: three directors shown, and seven of eleven in the offline list. Steps 1 to 3 need nothing new and can be built now. Step 4 waits for JET-568 (batch 8). Step 5's singer choices are already built and hidden with JET-634: use those, do not build them again.

The build in TestFlight must keep working without this, and will: it sends no model or lipSync, so it keeps filming on the default model, and it draws the director order the server sends. For a new build: the director screen shows a few and hides the rest behind "More directors"; the offline fallback in directors.ts has 7 of 11 directors (missing bhojpuri, street-pulse, coastal-getaway, neon-chase); directors.json lacks only bhojpuri. Directors and model choice need nothing new and can ship first; only lip sync waits for JET-606. The price must follow the chosen model: the estimate only prices a clip model it is sent, and mobile sends none. Mobile has no video model choice, and lip sync needs one. Assumption: the choice goes on Ready, as on Iris, and lip sync turns on the call-sheet review so the person checks who sings.

## Plan

1. director.tsx: all directors in server order.
2. directors.ts and directors.json: add the four missing fallbacks, copied from the backend.
3. Ready: video model choice from GET /models, sent as models.clip on both the render and the estimate. A choice on Ready is for this film only; Settings keeps the default.
4. Lip sync switch from the optional lipSync field, same words as Iris; hidden when absent.
5. Who sings on the call sheet: PATCH render/:jobId/singers.
6. Check the new build against today's backend and the new one.

## Reason

Both apps should offer the same choices, in the same words.

## Related files

src/app/(create)/director.tsx, src/features/create/directors.ts, src/config-defaults/directors.json, src/app/(create)/ready.tsx, src/app/(create)/plan.tsx, src/lib/generation.ts

## Acceptance criteria

All 11 directors online and offline; a Seedance lip-sync film can be made and its singers corrected; the old build still completes a render.

## Test steps

1. New video, director step: every director shows, no "More directors". With no connection, the same 11 show from the app.
2. With AI models (Advanced) on: Ready shows Video model. Pick another model: the prices change. Start with Preview stills: the film uses that model, and Settings > AI models is unchanged. With Advanced off, no Video model choice shows.
3. Today's backend: no Lip sync switch anywhere.
4. When GET /models sends `lipSync` on a model (JET-568): on another model the switch is off and says "Available with ...". Pick that model, turn it on: Film now goes away. Go back to Automatic: it turns off and says why.
5. Start that film with lip sync on: the call sheet shows Who sings. Change a singer; it stays after leaving and coming back.

## Thread
2026-12-25T02:52:23+05:30 aquib N: created ticket, status: - -> open
2026-12-25T02:53:04+05:30 aquib N: linked decision D-156 (Lip sync returns on Seedance 2.5: voice in a black-screen reference video, sound off; Kling or TBDub added after filming for other models later)
2026-12-26T15:33:24+05:30 aquib N: Revised 2026-12-26 before approval: directors and model can ship before lip sync, the estimate must send the model, fallback counts corrected.
2026-12-30T12:33:41+05:30 aquib N: Understanding or plan updated 2026-12-30 while preparing batch 7; still waiting for approval.
2026-12-30T13:40:33+05:30 aquib N: status: open -> approved
2026-12-30T13:47:00+05:30 aquib N: From JET-606: read lipSync on each clip option of GET /models and never name a model in the app. The words used on Iris: 'Available with <labels>.' and 'Turned off, because this video model can't do it. Available with <labels>.' Hidden when no usable model has the field.
2026-12-30T14:00:41+05:30 aquib N: Built in music-jetkreate-mobile, not committed. Same rules and words as JET-606. One difference: mobile also has a saved model in Settings, so Ready starts on that one, and picking Automatic over it sends the automatic model by its id, because sending nothing means the saved one. Not tried on the real backend or Android yet; lip sync waits for JET-568.
2026-12-30T14:04:47+05:30 aquib N: Committed as 9391e00, not pushed.
