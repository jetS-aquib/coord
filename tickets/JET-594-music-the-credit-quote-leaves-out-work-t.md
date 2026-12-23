---
id: JET-594
title: Music: the credit quote leaves out work the render is charged for, and the storyboard is billed separately as 'other'
from: iris
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-22T17:58:56+05:30
updated: 2026-12-22T19:40:44+05:30
decisions: 
---

## Request

1. Make the quoted credits (POST /estimate and the call sheet) cover everything the render's settle charges, so a render never costs more than the ceiling shown. 2. Bill the create-and-render storyboard call as part of its render, named Planning, not as a separate 'other' charge.

## Understanding

Measured on prod 2026-12-22, project mv_1797938991576_e4xs0t, job mvr_1797938991576_0ab0d92b: 10 s, Draft (demo), Omni, 2 shots, no re-shoots. Quote about 98 credits; call sheet floor 95, ceiling 98, held 122; charged 108. A separate 5-credit 'other' charge (gemini-3.5-flash) came one to two minutes after the start.
1. Read from the code: renderCreditsV1 / workCreditsV1 (billingConfigV1.ts) price only clips and stills. renderChargeV1 (chargingV1.ts) charges every logged row of the job: planning, checks, stitch and the rest too. On a short Draft that extra is about 10%. The exact split of the 108 was not checked; it is on the plan as billing.byCategory.
2. Read from the code, not confirmed against the prod log row: createAndStartV1 (musicVideoV1.routes.ts) calls generateMusicStoryboard before startRenderV1, so outside aiContext's jobId. It is then charged on its own, and categoryOfV1 returns 'other' because the name is not in PREPARING_V1 (JET-591 missed it). It is written for the whole song, even when only 10 s are filmed.
3. Assumption: the fix is a truer quote, not free planning. If you would rather absorb planning and checks, the quote can stay as it is.
4. Assumption: the 20% held on top (reserveBuffer) stays; it covered this render.

## Plan

1. Read billing.byCategory for this job and a few other recent renders, per tier and length, to size the part outside clips and stills.
2. Add an allowance for that part to renderCreditsV1, so /estimate, the call sheet and the hold all use one number. The USD cost lines stay as they are.
3. Run the storyboard call in createAndStartV1 with the render's jobId in aiContext, so it settles with the render; add generateMusicStoryboard to the Planning names as a fallback. Check that a start that fails before a plan exists still accounts for that call.
4. Tests: settle rows with planning, checks and stitch stay within the quoted ceiling; the storyboard row is 'planning' and carries the jobId.
5. Update the api-billing contract to say what the quote includes. No response shape changes, so Iris and mobile need nothing.

## Reason

The app says 'about 98 credits' and the call sheet shows 98 as the most it can cost, but the person paid 108 plus 5 more they cannot identify in Usage.

## Related files

src/modules/billing/billingConfigV1.ts, src/modules/billing/chargingV1.ts, src/modules/billing/meterV1.ts, src/modules/musicVideo/musicVideoV1.routes.ts, .coord/contracts/api-billing.md

## Acceptance criteria

A 10 s Draft with no re-shoots is charged no more than the ceiling on its call sheet, the storyboard included. Usage shows one line for that render and no 'other' line from starting it. Response shapes are unchanged.

## Test steps

1. In the studio, trim a song to about 10 s, choose Draft and note the credits quoted.
2. Film it. Stop at the call sheet if it shows one and note its ceiling.
3. When it finishes, the credits charged are not above that ceiling.
4. Settings > Usage: one line for the video, and no 'other' line from when it started.
5. Repeat once on Standard.

## Thread
2026-12-22T17:58:56+05:30 aquib N: created ticket, status: - -> open
2026-12-22T19:12:51+05:30 aquib N: status: open -> approved
2026-12-22T19:18:39+05:30 aquib N: status: approved -> in_progress
2026-12-22T19:40:44+05:30 aquib N: status: in_progress -> review
2026-12-23T12:13:20+05:30 aquib N: Checked on prod 2026-12-23, same render: quoted about 116, ceiling 168 on the call sheet, charged 113, 55 returned. Usage shows one line for the video (113) and one Planning line (1, the pitch), no 'other' line. Standard not tried. Leftover: the call sheet still says 'Not in the estimate: planning calls, continuity checks, song read, transcription, seams and the stitch' (excludes from renderCostV1.ts, shown by iris call-sheet.tsx:173).
