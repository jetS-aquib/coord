---
id: JET-606
title: Music studio: show every director in our order, and one lip-sync switch the server controls
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: approved
created: 2026-12-25T02:52:19+05:30
updated: 2026-12-30T13:40:29+05:30
decisions: D-156
---

## Request

List all directors with the ones we trust most on top, and bring back the Lip sync switch for models that support it.

## Understanding

Checked 2026-12-30: the order on the server is built (JET-601), and Iris still shows three with "More directors". Steps 1 and the hiding rule can be built and tested now. The switch itself only appears after JET-568 (batch 8) sends the field, so its real try, with a Seedance film, belongs to batch 8.

Small, additive. GET /music-videos/directors already returns all 11 in our order (JET-601); Iris shows three and hides the rest behind "More directors", so show them all in the order received. Lip sync returns once JET-568 ships: GET /models will carry an optional lipSync: true per clip model. The switch keeps one name and one place. Assumption: on a model without lip sync it is visible but disabled and says "Available with Seedance". Iris stops hardcoding seedance-2-5, so Omni lip sync later needs no Iris change. The tool behind it is never named. No lipSync field in the answer means the switch stays hidden, as today.

## Plan

1. step-director.tsx: all directors, server order, no collapse; keep "I'll direct myself".
2. Read lipSync from the models answer; replace LIP_SYNC_ENABLED and the seedance-2-5 check in use-studio.ts.
3. step-ready.tsx: switch, disabled with the reason when the model cannot.
4. Changing to a model without lip sync turns it off and says so.
5. Tests for both answers, with and without the field.

## Reason

Users should see one steady control while the engine behind it changes.

## Related files

apps/iris/components/music-studio/step-director.tsx, apps/iris/components/music-studio/use-studio.ts, apps/iris/components/music-studio/step-ready.tsx, apps/iris/lib/music-studio/types.ts

## Acceptance criteria

All 11 directors visible in server order; with Omni the switch is off and explains why; with Seedance it works and opens Who sings; against today's backend nothing changes except the full director list.

## Test steps

—

## Thread
2026-12-25T02:52:19+05:30 aquib N: created ticket, status: - -> open
2026-12-25T02:53:04+05:30 aquib N: linked decision D-156 (Lip sync returns on Seedance 2.5: voice in a black-screen reference video, sound off; Kling or TBDub added after filming for other models later)
2026-12-30T12:33:41+05:30 aquib N: Understanding or plan updated 2026-12-30 while preparing batch 7; still waiting for approval.
2026-12-30T13:40:29+05:30 aquib N: status: open -> approved
2026-12-30T13:47:00+05:30 aquib N: Built in iris, not committed. The switch follows lipSync on each clip model in GET /models; no model is named in the code. Its reason text uses the labels the server sends, so it changes by itself when more models can. Checked in Chrome on the real backend with only that field faked: Automatic (disabled, 'Available with Seedance 2.5'), Seedance (works, Film now goes away), back to Automatic (turned off and says so), Omni enabled by the server (works), no field (hidden). All 11 directors show. No render was started. The backend part is noted on JET-568.
