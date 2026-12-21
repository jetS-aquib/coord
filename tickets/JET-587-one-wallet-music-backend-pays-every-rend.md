---
id: JET-587
title: One wallet: music backend pays every render from Iris (holds, settle, refilm holds, read endpoints from Iris)
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: open
created: 2026-12-21T15:17:36+05:30
updated: 2026-12-21T17:28:28+05:30
decisions: D-147, D-150
---

## Request

Replace the music wallet with calls to the Iris internal music API (JET-585). Keep the mobile billing API shapes unchanged.

## Understanding

Cut-over without a dual path (no real users; rollback = redeploy). Iris first, then music records; deterministic mvideo: keys; balance never negative (Iris caps, uncollected recorded). /billing/me, /history, /usage keep shapes and add wallet:'iris'. Team = isTrustedV1 asks Iris for plan team on first link; grantEligibilityV1 decides skipStarter. Unverified email -> 403 email_unverified. CreditLedgerV1 / CreditAccountV1 money fields stop being written (kept read-only); timezone kept. Every path that wrote or read the music wallet moves: renders, the unstarted-render release, per-call billing (dbLogger -> billForLogV1), music admin money routes, the admin user view and data export, cost reports by plan, liability, and model flags that target a plan. Assumptions: (1) music admin money writes answer 410 moved_to_atlas rather than being deleted, so an old admin build gets a clear message; (2) model flags get plan_id = the Iris plan key (free/team), so any PostHog flag aimed at an old music plan id must be retargeted by hand; (3) liability and cost-by-plan live in Atlas Usage from now on.

## Plan

1. irisWalletV1.ts: signed client (10s, 3 retries), error mapping (402/403/503 wallet_unavailable), ensureIrisUserV1, assertIrisLimitsV1.
2. User.irisUserId; RenderPlanV1.billing gains irisUserId, holdKeys, heldList, irisHeld, irisCharged, uncollected, settledAt.
3. chargingV1: reserveRenderV1/resume/new reserveRefilmV1/settleRenderV1/billForLogV1/requireCreditsV1/checkAnomalyV1 call Iris; remove music-wallet postings and credit limits; settleStaleRendersV1 hourly + boot.
4. renderOrchestratorV1 unstarted path (today postV1 settle:<job>:unstarted) releases the Iris hold instead.
5. Re-film routes hold first.
6. /billing/me, /history, /usage from Iris (mapping per plan doc); estimate x factor; call sheet/summary show Iris amounts.
7. Music admin money: POST /api/admin/billing/users/:id/{grant,plan,zero,freeze,unfreeze} and draft/publish/rollback of the 'plans' config kind answer 410 moved_to_atlas {atlasUrl}. GET /billing/users/:id and the admin user view (admin.ts) add irisWallet {available, held, plan, frozen} from Iris account. /liability and cost reports grouped or filtered by plan answer 410 moved_to_atlas; other cost groups, rate card, settings, unit costs unchanged. Admin /billing/ledger stays read-only (rows from before the cut-over).
8. Admin data export (admin.ts): credits from Iris account + ledger; legacy ledger rows kept in the export.
9. userModelsV1: plan_id for model flags comes from the Iris plan key.
10. partner.ts stores irisUserId; deleteAccount calls users/unlink.
11. scripts/moveBalancesToIrisV1.ts one-off.
12. Update api-billing.md (wallet, irisWallet, feature_locked, email_unverified, moved_to_atlas).

## Reason

Iris becomes the only wallet; music keeps references only.

## Related files

src/modules/billing/*, src/models/User.ts, src/models/RenderPlanV1.ts, src/pipeline/run/renderOrchestratorV1.ts, src/routes/musicVideoV1.routes.ts, src/modules/auth/partner.ts, src/modules/auth/deleteAccount.ts, src/routes/admin.ts, src/utils/dbLogger.ts, src/services/models/userModelsV1.ts, scripts/moveBalancesToIrisV1.ts

## Acceptance criteria

Renders hold/settle on Iris with mvideo: keys; crash between Iris and music replays to the same amount; mobile Credits screen unchanged in shape and correct; limits come from Atlas plans.

## Test steps

—

## Thread
2026-12-21T15:17:36+05:30 aquib N: created ticket, status: - -> open
2026-12-21T15:17:45+05:30 aquib N: linked decision D-147 (One platform wallet: Iris ledger pays every music render; Atlas manages music money and people)
2026-12-21T17:19:57+05:30 aquib N: Revised before approval: plan now also covers the unstarted-render release, music admin money routes (410 moved_to_atlas), irisWallet on the admin user view, data export, liability and cost-by-plan moving to Atlas, and model flags using the Iris plan key. Assumption: PostHog flags aimed at old music plan ids get retargeted to free/team.
2026-12-21T17:28:28+05:30 aquib N: linked decision D-150 (Unified wallet first: Iris holds and charges every music render; plans, limits, Team and freeze stay in music)
2026-12-21T17:29:04+05:30 aquib N: Revised before approval for D-150: one wallet only. Plans, limits, Team (PostHog) and freeze stay in music; no plan_team, music_plan_limits, music_freeze or Atlas Music pages in this step.
