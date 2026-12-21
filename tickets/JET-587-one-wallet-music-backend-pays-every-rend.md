---
id: JET-587
title: Unified wallet: music renders hold and charge on Iris; music plans keep limits only
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: open
created: 2026-12-21T15:17:36+05:30
updated: 2026-12-21T17:28:28+05:30
decisions: D-147, D-150
---

## Request

Replace the music wallet with calls to the Iris internal music API (JET-585). Keep the mobile billing API shapes unchanged. Plans, limits, Team (PostHog) and freeze stay in music (D-150).

## Understanding

Cut-over without a dual path (no real users; rollback = redeploy). Iris first, then music records; deterministic mvideo: keys; balance never negative (Iris caps, uncollected recorded). Music plans (BillingConfigV1 plans) keep only limits: allowedTiers, maxVideoSeconds, rendersPerDay, concurrentRenders; plan assignment (admin + PostHog launch-limits trusted list) and freeze (CreditAccountV1.frozen) unchanged. Money fields (signupGrant, refill, rollover, maxBalance, credit caps perDay/perWeek/perMonth) stay in the schema so old drafts still validate, but nothing reads them. CreditAccountV1 balance/refill fields and CreditLedgerV1 stop being written (kept read-only). Signup credits come from Iris (its default plan's starter credits); grantEligibilityV1 decides skipStarter. Unverified email -> 403 email_unverified. /billing/me, /history, /usage keep their shapes and add wallet:'iris'.

## Plan

1. irisWalletV1.ts: signed client (10s, 3 retries), error mapping (402 insufficient_credits, 503 wallet_unavailable), ensureIrisUserV1.
2. User.irisUserId; RenderPlanV1.billing gains irisUserId, holdKeys, heldList, irisHeld, irisCharged, uncollected, settledAt.
3. chargingV1: reserveRenderV1/resume/new reserveRefilmV1/settleRenderV1/billForLogV1/requireCreditsV1/checkAnomalyV1 hold and charge on Iris; render limits keep coming from the music plan; credit caps removed; settleStaleRendersV1 hourly + boot.
4. renderOrchestratorV1 unstarted path releases the Iris hold.
5. Re-film routes hold first.
6. creditsV1.accountV1: no refills, signup grants or expiries; keeps plan resolution (incl. trusted), frozen and timezone.
7. /billing/me: balance from Iris, plan + limits from the music plan, refill = Iris plan monthly credits (null when 0); /history and /usage from the Iris ledger (mapping per plan doc); estimate x factor; call sheet/summary show Iris amounts.
8. Music admin: POST /billing/users/:id/{grant,zero} and GET /liability answer 410 moved_to_atlas {atlasUrl}; GET /billing/users/:id and the admin user view add irisWallet; data export reads credits from Iris (old ledger rows kept). Plan assignment, freeze and the plans editor stay.
9. partner.ts stores irisUserId; deleteAccount calls users/unlink.
10. scripts/moveBalancesToIrisV1.ts one-off (test/team balances -> Iris award, key mvideo-move:<userId>).
11. Update api-billing.md (wallet, irisWallet, email_unverified, moved_to_atlas).

## Reason

Iris becomes the only wallet; music keeps references only.

## Related files

src/modules/billing/*, src/models/User.ts, src/models/RenderPlanV1.ts, src/pipeline/run/renderOrchestratorV1.ts, src/routes/musicVideoV1.routes.ts, src/routes/admin.ts, src/utils/dbLogger.ts, src/modules/auth/partner.ts, src/modules/auth/deleteAccount.ts, scripts/moveBalancesToIrisV1.ts

## Acceptance criteria

Renders hold/settle on Iris with mvideo: keys; a crash between Iris and music replays to the same amount; mobile Credits screen unchanged in shape and shows the Iris balance; Team users (PostHog list) keep their higher limits; an Atlas award is spendable in the app.

## Test steps

—

## Thread
2026-12-21T15:17:36+05:30 aquib N: created ticket, status: - -> open
2026-12-21T15:17:45+05:30 aquib N: linked decision D-147 (One platform wallet: Iris ledger pays every music render; Atlas manages music money and people)
2026-12-21T17:19:57+05:30 aquib N: Revised before approval: plan now also covers the unstarted-render release, music admin money routes (410 moved_to_atlas), irisWallet on the admin user view, data export, liability and cost-by-plan moving to Atlas, and model flags using the Iris plan key. Assumption: PostHog flags aimed at old music plan ids get retargeted to free/team.
2026-12-21T17:28:28+05:30 aquib N: linked decision D-150 (Unified wallet first: Iris holds and charges every music render; plans, limits, Team and freeze stay in music)
2026-12-21T17:29:04+05:30 aquib N: Revised before approval for D-150: one wallet only. Plans, limits, Team (PostHog) and freeze stay in music; no plan_team, music_plan_limits, music_freeze or Atlas Music pages in this step.
