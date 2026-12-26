---
id: JET-602
title: Cleanup 3: every AI call logged with its reason and priced from one table, redos at 0% for now
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-25T02:52:11+05:30
updated: 2026-12-26T23:08:34+05:30
decisions: 
---

## Request

Log every AI call (planning, story, critics, checks, pictures, filming) with why it ran, and price each kind of work from one table an admin can change. Re-shoots stay free today by being set to 0%, and can be charged later without a release. Every deduction happens in the Iris wallet: music only tells Iris how much.

## Understanding

Widened 2026-12-26 at the dev's request; before, it only recorded reasons and changed no charge. GenerationLog already has model, USD, job, step and category, and every call in this backend passes one sink. Missing: the reason, the shot, the provider's operation id, failed attempts, test vs customer. settings.freeReshoots is one on/off switch, frozen per render. By reading renderChargeV1 (not reproduced): only the kept take of each shot is charged, so a person's own refilm is free as well as our mistakes. Those must be told apart: our redo (a check rejected it, or it failed) and your redo (the person asked for a change). Assumptions: both start at 0% and everything else at 100%, so nobody is charged differently on day one; the table lives in the versioned billing settings that exist now, and how much is sent to Iris as a USD amount, which Iris turns into credits by its own price rules (D-152); an existing freeReshoots field keeps its meaning for the mobile app. Song read is billed on a flat estimate because video-processing does not report its cost; it is marked as an estimate until a separate request there. Wallet rule (dev's, 2026-12-26): Iris owns the balance and every transaction. Music works out the amount, sends it through irisWalletV1 (hold, settle, charge, release) and records Iris's answer; it never keeps or changes a balance. The code already works this way: no path was found that debits a music-side balance, and CreditLedgerV1 is read-only history. Two gaps, from reading the code: (a) a call outside a render is charged once after it runs, and if Iris is still down after the retries the error is only printed, so that deduction is lost (renders are safe, an hourly sweep settles them again); (b) Iris is sent only the amount to charge as costUsd, so with discounts its own cost figures read low unless the full cost travels in meta. No Iris change is needed: meta already accepts extra fields. Compatibility rule (dev's): additive only. The live TestFlight build and current Iris keep working unchanged. Code rules (dev's, 2026-12-26): simple code; a file opens with two or three lines saying what it does and why; a short JSDoc on each shared function; long history moves out of headers into requests; aim for under 400 lines a file; code sits in the folder of its layer; a split is its own commit that only moves code.

## Plan

1. A failing-or-passing test first: what a user's own refilm is charged today.
2. Optional fields on GenerationLog: reason (first take, our redo, your redo, second take, song version), clipIndex, operationId, purpose (customer or test), paidWith (cash or credits), estimated.
3. Pass the reason from where it is known (verifyV1, clipsV1, the refilm and edit routes). Log failed paid attempts.
4. Price table in billing settings: a percentage per kind of work, 0 to 100, plus an optional offer end date. Seed: both redos 0, the rest 100. Frozen on the render at start, as freeReshoots is.
5. renderChargeV1 and the up-front hold both read the table. freeReshoots is answered from it.
6. Optional response fields: per kind, real credits, charged credits, and free because of the launch offer.
7. Our test scripts write through the same logger with purpose=test, never charged to a user.
8. A cost report by reason, kind and purpose.
9. Amount sent to Iris = cost x the table's percentage. Send the full cost, percentage and reason in meta, as providerCostUsd (Iris already writes realCostUsd itself for uncollected amounts). purpose=test is never sent.
10. Never lose a deduction: mark a per-call charge as pending on its log row before calling Iris, clear it on Iris's answer, and let the existing hourly sweep resend what is pending with the same mvideo:call:<logId> key, so it can't be charged twice.
11. Credits shown as charged are always Iris's answer. Credits for a free item are an estimate from Iris's factor, and marked so.
12. A test that fails if anything outside irisWalletV1 calls the wallet API, or any code changes a music-side balance.

## Reason

The dev wants every AI call logged and charged through credits, free redos that can be priced later and are shown openly as an offer, and a record of what Seedance cost and why.

## Related files

src/models/GenerationLog.ts, src/utils/dbLogger.ts, src/utils/tokenLogger.ts, src/pipeline/qa/verifyV1.ts, src/pipeline/generation/clipsV1.ts, scripts/rnd, src/modules/billing/billingConfigV1.ts, src/modules/billing/seedBillingV1.ts, src/modules/billing/chargingV1.ts, src/modules/billing/meterV1.ts, src/modules/billing/usageV1.ts, src/modules/billing/irisWalletV1.ts, .coord/contracts/api-music-wallet.md (read only)

## Acceptance criteria

One render's rows add up to its provider cost and each row says why. With the seeded table, a finished render is charged exactly what it is today. With your redo at 50% and our redo at 0%, a render with one of each charges half of the first and none of the second, and one already running keeps its old terms. A 0% item still shows its real cost. Test spending is separate from customers' and never reaches Iris. Every credit deducted has a matching Iris ledger entry, and no balance is changed in music. With Iris down during a call outside a render, the charge arrives once after it is back, and never twice. Depends on JET-600.

## Test steps

In music-jetkreate-backend, branch feat/batch-3-money-and-logs (ce49dd4 to 5cc6169, not pushed). Steps 1 to 4 spend nothing.

1. Run `MONGO_TEST_URI=mongodb://127.0.0.1:27017 npx vitest run src/modules/billing src/services/ai/aiCallsAreLogged.test.ts src/modules/musicVideo/mobileBuild19.contract.test.ts`. All pass. They use a fake Iris and cover: a finished render charged as before, your redo at 50% with our redo at 0%, a running render keeping its old prices, a charge arriving once after Iris was down, tests never reaching Iris, and only irisWalletV1 calling the wallet.
2. Open a finished film whose credits have settled, in Iris or the mobile app. The bill's lines add up to what was charged, and free work shows as free.
3. Signed in as an admin, request `GET /api/admin/billing/work-costs`. Each row shows a kind of work, a reason, customer or test, and its USD cost. Rows from before this work say "(none)".
4. In Atlas, find the same film's charge. It matches the amount on the bill.
5. Costs credits, so only when you want it: make one short Draft film. In the generationlogs collection every row with its jobId has a reason and a purpose, and its costs add up to what the film cost us. Ask for one scene again: its rows say your_redo, and filming it is not charged.

Known and left as is: planning an edit on a finished film and then cancelling is logged, not charged at that moment (about 0.14 of a cent). A server restart within about 5 seconds of a render failing before it has a plan can lose its storyboard charge. scripts/rnd/concurrentRenders.ts films through a running server, so the account whose token it uses pays.

## Thread
2026-12-25T02:52:11+05:30 aquib N: created ticket, status: - -> open
2026-12-26T15:02:40+05:30 aquib N: Revised 2026-12-26 after the dev's feedback on the plan, before approval: widened: every AI call logged with its reason, a price table per kind of work, our redo and your redo both at 0% for now. It can change charges once someone edits the table, so please read this one again.
2026-12-26T15:06:06+05:30 aquib N: Revised before approval at the dev's request: Iris makes every deduction, music only sends the amount (USD, Iris converts to credits, D-152). Added steps 9 to 12: full cost and reason in meta, lost per-call charges resent by the hourly sweep with the same key, shown credits come from Iris, and a test that nothing bypasses the wallet. No Iris change needed.
2026-12-26T19:24:52+05:30 aquib N: status: open -> approved
2026-12-26T23:08:34+05:30 aquib N: status: approved -> in_progress
2026-12-26T23:08:34+05:30 aquib N: status: in_progress -> review
