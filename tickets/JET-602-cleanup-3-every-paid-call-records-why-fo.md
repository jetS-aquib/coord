---
id: JET-602
title: Cleanup 3: every paid call records why, for which shot, and whether it was a test
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: open
created: 2026-12-25T02:52:11+05:30
updated: 2026-12-25T02:52:11+05:30
decisions: 
---

## Request

Log what we spend on models and why, Seedance above all, because we pay cash for it.

## Understanding

GenerationLog already has model, USD, job and step. Missing: the reason (first take, second take, retake after a check, user refilm), the shot, the provider's operation id, failed attempts, and test vs customer. Google calls are logged too, marked as credits. Assumes nothing here changes what a user is charged. Compatibility rule (dev's): additive only. The live TestFlight build and current Iris keep working unchanged: no route, field, director id or clip index changes meaning; new fields are optional and absent means today's behaviour; old plans still open, edit and undo.

## Plan

1. Optional fields on GenerationLog: reason, clipIndex, operationId, purpose (customer or test), paidWith (cash or credits).
2. Pass the reason from where it is known (verifyV1, clipsV1).
3. Log failed paid attempts.
4. Test scripts write through the same logger as purpose=test.
5. A cost report split by reason and purpose.

## Reason

The dev wants a record of how much was spent on Seedance and why.

## Related files

src/models/GenerationLog.ts, src/utils/dbLogger.ts, src/utils/tokenLogger.ts, src/pipeline/qa/verifyV1.ts, src/pipeline/generation/clipsV1.ts, scripts/rnd

## Acceptance criteria

One render's rows add up to its provider cost, and each row says why; test spending can be separated from customer spending; user charges are unchanged.

## Test steps

—

## Thread
2026-12-25T02:52:11+05:30 aquib N: created ticket, status: - -> open
