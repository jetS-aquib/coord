---
id: JET-587
title: One wallet: music backend pays every render from Iris (holds, settle, refilm holds, read endpoints from Iris)
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: open
created: 2026-12-21T15:17:36+05:30
updated: 2026-12-21T15:17:45+05:30
decisions: D-147
---

## Request

Replace the music wallet with calls to the Iris internal music API (JET-585). Keep the mobile billing API shapes unchanged.

## Understanding

Cut-over without a dual path (no real users; rollback = redeploy). Iris first, then music records; deterministic mvideo: keys; balance never negative (Iris caps, uncollected recorded). /billing/me, /history, /usage keep shapes and add wallet:'iris'. Team = isTrustedV1 asks Iris for plan team on first link; grantEligibilityV1 decides skipStarter. Unverified email -> 403 email_unverified. CreditLedgerV1 / CreditAccountV1 money fields stop being written (kept read-only); timezone kept.

## Plan

1. irisWalletV1.ts: signed client (10s, 3 retries), error mapping (402/403/503 wallet_unavailable), ensureIrisUserV1, assertIrisLimitsV1.
2. User.irisUserId; RenderPlanV1.billing gains irisUserId, holdKeys, heldList, irisHeld, irisCharged, uncollected, settledAt.
3. chargingV1: reserveRenderV1/resume/new reserveRefilmV1/settleRenderV1/billForLogV1/requireCreditsV1/checkAnomalyV1 call Iris; remove music-wallet postings and credit limits; settleStaleRendersV1 hourly + boot.
4. Re-film routes hold first.
5. /billing/me, /history, /usage from Iris (mapping per plan doc); estimate x factor; call sheet/summary show Iris amounts.
6. partner.ts stores irisUserId; deleteAccount calls users/unlink.
7. scripts/moveBalancesToIrisV1.ts one-off.
8. Update api-billing.md (wallet, feature_locked, email_unverified).

## Reason

Iris becomes the only wallet; music keeps references only.

## Related files

src/modules/billing/*, src/models/User.ts, src/models/RenderPlanV1.ts, src/pipeline/run/renderOrchestratorV1.ts, src/routes/musicVideoV1.routes.ts, src/modules/auth/partner.ts, src/modules/auth/deleteAccount.ts, scripts/moveBalancesToIrisV1.ts

## Acceptance criteria

Renders hold/settle on Iris with mvideo: keys; crash between Iris and music replays to the same amount; mobile Credits screen unchanged in shape and correct; limits come from Atlas plans.

## Test steps

—

## Thread
2026-12-21T15:17:36+05:30 aquib N: created ticket, status: - -> open
2026-12-21T15:17:45+05:30 aquib N: linked decision D-147 (One platform wallet: Iris ledger pays every music render; Atlas manages music money and people)
