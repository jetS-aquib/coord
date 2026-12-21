---
id: JET-587
title: Iris owns music billing: renders hold and charge on Iris by USD cost; limits from Iris; music plans and credit pricing retired
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: open
created: 2026-12-21T15:17:36+05:30
updated: 2026-12-21T18:02:07+05:30
decisions: D-147, D-150, D-151
---

## Request

Replace the music wallet, plans and credit pricing with Iris (JET-585, D-151). Keep the mobile billing API shapes unchanged, and keep the shared server able to make videos for the build in Apple review.

## Understanding

Cut-over without a dual path (rollback = redeploy). Iris first, then music records; deterministic mvideo: keys; never negative. Music sends USD cost (estimate ceiling for holds, actual for settle); Iris prices. Limits (tiers, max length, per day, at once, locked) come from Iris account; music enforces them with today's error codes. Music keeps: provider USD cost catalog, free reshoots, hold buffer, abuse checks (grantEligibilityV1 -> skipStarter), per-day window timezone, safety switches (dailySpendUsd, signups, kill switches). Retired: BillingConfigV1 'plans' kind, plan assignment, CreditAccountV1 money/plan/frozen fields, isTrustedV1 -> Team mapping, credit prices/creditsPerUsd/tierMultiplier, weeklyRenderSeconds (credits always enforced now), CreditLedgerV1 writes (kept read-only). Old builds (incl. the one in Apple review) only ever see error codes they already handle: Iris unreachable maps to the existing busy/capacity response. Model flags get plan_id = Iris plan key (flags aimed at 'trusted' retargeted by hand). Music gets its own PostHog project; person property plan set from Iris. The shared staging server (used by the Apple review build) is not switched until that build is approved; everything is tested locally first.

## Plan

1. irisWalletV1.ts: signed client (10s, 3 retries), error mapping to existing codes (insufficient_credits, account frozen -> existing refusal, Iris down -> existing busy/capacity 503), ensureIrisUserV1, irisLimitsV1 (tier_not_in_plan, video_too_long, concurrent_limit, render_limit).
2. User.irisUserId; RenderPlanV1.billing gains irisUserId, holdKeys, heldUsd, irisHeld, irisCharged, uncollected, settledAt.
3. chargingV1: estimate ceiling in USD from the cost catalog x (1 + hold buffer); reserveRenderV1/resume/new reserveRefilmV1/settleRenderV1/billForLogV1/requireCreditsV1/checkAnomalyV1 hold and charge on Iris; settleStaleRendersV1 hourly + boot. renderOrchestratorV1 unstarted path releases the Iris hold.
4. Re-film routes hold first.
5. Retire plans/limits/credit pricing in creditsV1, billingConfigV1 and billing admin routes (410 moved_to_atlas {atlasUrl}); rate card keeps costUsd only; seedBillingV1 updated.
6. /billing/me: balance, plan, limits and refill (Iris plan monthly credits) from Iris; /history and /usage from the Iris ledger; estimate and call sheet show Iris credits (Iris quote); same shapes + wallet:'iris'.
7. Admin user view + data export read from Iris (irisWallet); userModelsV1 plan_id from Iris plan key.
8. PostHog: env for the new music project; set person property plan from Iris on sign-in/billing read.
9. partner.ts stores irisUserId; deleteAccount calls users/unlink.
10. scripts/moveBalancesToIrisV1.ts (balances -> Iris award, key mvideo-move:<userId>); scripts/seedReviewerV1.ts gives the Apple reviewer account an award and generous person limits.
11. Before switching the shared server: local end-to-end (simulator -> local music -> local Iris on a Neon branch), mobile error-code check, then switch only after the review build is approved; first act after deploy = one full render with the reviewer account.
12. Update api-billing.md (wallet, irisWallet, moved_to_atlas).

## Reason

Iris becomes the only wallet; music keeps references only.

## Related files

src/modules/billing/*, src/models/User.ts, src/models/RenderPlanV1.ts, src/models/CreditAccountV1.ts, src/pipeline/run/renderOrchestratorV1.ts, src/routes/musicVideoV1.routes.ts, src/routes/admin.ts, src/utils/dbLogger.ts, src/services/models/userModelsV1.ts, src/middleware/generationLimiter.ts, src/config/flags.ts, src/config/env.ts, src/modules/auth/partner.ts, src/modules/auth/deleteAccount.ts, scripts/moveBalancesToIrisV1.ts, scripts/seedReviewerV1.ts

## Acceptance criteria

Renders hold/settle on Iris with mvideo: keys and USD cost; crash between Iris and music replays to the same amount; a 3-min song renders on any plan whose limits allow it; Atlas limit and price changes apply on the next render; mobile Credits screen unchanged in shape; the Apple review build makes a full video after the switch with the reviewer account.

## Test steps

—

## Thread
2026-12-21T15:17:36+05:30 aquib N: created ticket, status: - -> open
2026-12-21T15:17:45+05:30 aquib N: linked decision D-147 (One platform wallet: Iris ledger pays every music render; Atlas manages music money and people)
2026-12-21T17:19:57+05:30 aquib N: Revised before approval: plan now also covers the unstarted-render release, music admin money routes (410 moved_to_atlas), irisWallet on the admin user view, data export, liability and cost-by-plan moving to Atlas, and model flags using the Iris plan key. Assumption: PostHog flags aimed at old music plan ids get retargeted to free/team.
2026-12-21T17:28:28+05:30 aquib N: linked decision D-150 (Unified wallet first: Iris holds and charges every music render; plans, limits, Team and freeze stay in music)
2026-12-21T17:29:04+05:30 aquib N: Revised before approval for D-150: one wallet only. Plans, limits, Team (PostHog) and freeze stay in music; no plan_team, music_plan_limits, music_freeze or Atlas Music pages in this step.
2026-12-21T18:02:07+05:30 aquib N: linked decision D-151 (Iris owns all music billing: plans, credits, price and per-plan/per-person music limits; music keeps cost measurement and safety switches)
2026-12-21T18:02:50+05:30 aquib N: Revised before approval for D-151: Iris owns plans, credits, price (music sends USD cost) and music limits (music_limits: all tiers on every plan, length configurable, per-person rows for Team/freeze). Shared server not switched while the Apple review build depends on it.
