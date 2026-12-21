---
id: JET-587
title: Iris owns music billing: renders hold/charge on Iris by USD cost; models, tiers and limits from the Iris plan with safe fallback
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-21T15:17:36+05:30
updated: 2026-12-22T00:55:49+05:30
decisions: D-147, D-150, D-151, D-152, D-153, D-154
---

## Request

Replace the music wallet, plans and credit pricing with Iris (JET-585, D-151). Keep the mobile billing API shapes unchanged, and keep the shared server able to make videos for the build in Apple review.

## Understanding

Cut-over without a dual path (rollback = redeploy). Iris first, then music records; mvideo: keys; never negative. Plans work as in Iris (D-152): the tier→model step picks a model, and if the person's plan locks it music falls back to the next allowed model for the step, ending at Omni (always allowed for music); resolution and clip length clamp to the plan ceiling; a locked quality (music-tier-*) falls back to the best open one. Never refuse a render for a locked model or quality. Refusals use only codes old builds handle: insufficient_credits, account_frozen, capacity (Iris down), render_limit (renders a day, song too long), concurrent_limit. Startup check: every music model id must exist in Iris's catalog (account.catalog), else alert and treat it open. Music keeps: provider USD cost catalog, free reshoots, hold buffer, abuse checks (skipStarter), per-day timezone, safety switches. Retired: BillingConfigV1 plans, plan assignment, CreditAccountV1 money/plan/frozen, isTrustedV1 → Team, credit prices/creditsPerUsd/tierMultiplier, weeklyRenderSeconds, CreditLedgerV1 writes (read-only). Model flags get plan_id = Iris plan key. Own PostHog project; person property plan from Iris. Shared staging server (Apple review build) switched only after that build is approved; tested locally first.

## Plan

1. irisWalletV1.ts: signed client (10s, 3 retries), error mapping to existing codes, ensureIrisUserV1, irisAccountV1 (one call per render start).
2. planRulesV1.ts: modelFor(step, tier, access) with fallback chain ending at Omni; clamp(resolution, clipSeconds, ceiling); tierFor(asked, lockedFeatures); limits check (renders a day, song length, at once, locked). Unit tests incl. 'every plan can render a 3-min song'.
3. User.irisUserId; RenderPlanV1.billing gains irisUserId, holdKeys, heldUsd, irisHeld, irisCharged, uncollected, settledAt, plus resolved model/tier recorded on the plan.
4. chargingV1: ceiling USD from the cost catalog x (1 + buffer); reserveRenderV1/resume/new reserveRefilmV1/settleRenderV1/billForLogV1/requireCreditsV1/checkAnomalyV1 on Iris; settleStaleRendersV1 hourly + boot; unstarted path releases the hold.
5. Re-film routes hold first.
6. GET /api/v1/models and estimates respect the plan (locked models shown as not included, same shape).
7. Retire plans/limits/credit pricing; admin money routes 410 moved_to_atlas; rate card keeps costUsd only; seedBillingV1 updated.
8. /billing/me, /history, /usage from Iris, same shapes + wallet:'iris'; call sheet shows Iris credits.
9. Admin user view + export from Iris; userModelsV1 plan_id from Iris; PostHog project env + plan property.
10. partner.ts stores irisUserId; deleteAccount calls users/unlink.
11. scripts/moveBalancesToIrisV1.ts; scripts/seedReviewerV1.ts (award + music_limits person row for the Apple reviewer).
12. Local end-to-end first (simulator → local music → local Iris on a Neon branch); mobile error-code check; switch the shared server after Apple approval; one full render with the reviewer account right after.
13. Update api-billing.md (wallet, irisWallet, moved_to_atlas).

## Reason

Iris becomes the only wallet; music keeps references only.

## Related files

src/modules/billing/*, src/models/User.ts, src/models/RenderPlanV1.ts, src/models/CreditAccountV1.ts, src/pipeline/run/renderOrchestratorV1.ts, src/routes/musicVideoV1.routes.ts, src/routes/admin.ts, src/utils/dbLogger.ts, src/services/models/userModelsV1.ts, src/middleware/generationLimiter.ts, src/config/flags.ts, src/config/env.ts, src/modules/auth/partner.ts, src/modules/auth/deleteAccount.ts, scripts/moveBalancesToIrisV1.ts, scripts/seedReviewerV1.ts

## Acceptance criteria

Renders hold/settle on Iris with mvideo: keys and USD cost; crash replays to the same amount; a plan's Access rules decide models, resolution and clip length with fallback, never a refusal; a 3-min song renders on every plan by default; Atlas changes apply on the next render; mobile shapes unchanged; the Apple review build makes a full video after the switch.

## Test steps

Local: Iris on localhost:3000 (Neon branch), music .env has IRIS_BASE_URL=http://localhost:3000 and the same IRIS_PARTNER_SECRET.
1. Sign in to the app (simulator or Iris web Music studio) as a new user. Atlas → Customers shows that email on Free; music's GET /api/v1/billing/me shows the same balance and `wallet: "iris"`.
2. In Atlas, award that person enough credits for a song (a 3-min standard render holds about 1,400 credits at markup 1). Film a video. While it runs, Atlas shows a held `mvideo:reserve:<job>:start`; when it finishes, that row is settled and the balance drops by the charge, with the rest returned.
3. Atlas → plan Access: lock Seedance 2.5 and lock `music-tier-hero`. Ask for Best quality with Seedance: the render still starts, on Omni at Standard (log line "plan locks ...").
4. Atlas → customer → Pricing → Music: set renders a day = 1 and film again: the app shows the "no renders left today" message. Set locked: the app shows "on hold".
5. Stop Iris and start a render: the app shows "at capacity, try again shortly", nothing is held.

## Thread
2026-12-21T15:17:36+05:30 aquib N: created ticket, status: - -> open
2026-12-21T15:17:45+05:30 aquib N: linked decision D-147 (One platform wallet: Iris ledger pays every music render; Atlas manages music money and people)
2026-12-21T17:19:57+05:30 aquib N: Revised before approval: plan now also covers the unstarted-render release, music admin money routes (410 moved_to_atlas), irisWallet on the admin user view, data export, liability and cost-by-plan moving to Atlas, and model flags using the Iris plan key. Assumption: PostHog flags aimed at old music plan ids get retargeted to free/team.
2026-12-21T17:28:28+05:30 aquib N: linked decision D-150 (Unified wallet first: Iris holds and charges every music render; plans, limits, Team and freeze stay in music)
2026-12-21T17:29:04+05:30 aquib N: Revised before approval for D-150: one wallet only. Plans, limits, Team (PostHog) and freeze stay in music; no plan_team, music_plan_limits, music_freeze or Atlas Music pages in this step.
2026-12-21T18:02:07+05:30 aquib N: linked decision D-151 (Iris owns all music billing: plans, credits, price and per-plan/per-person music limits; music keeps cost measurement and safety switches)
2026-12-21T18:02:50+05:30 aquib N: Revised before approval for D-151: Iris owns plans, credits, price (music sends USD cost) and music limits (music_limits: all tiers on every plan, length configurable, per-person rows for Team/freeze). Shared server not switched while the Apple review build depends on it.
2026-12-21T18:21:26+05:30 aquib N: linked decision D-152 (Music uses Iris plans as Studio does: shared Plans → Access model rules, queue limits and price rules; music_limits only for renders a day, song length and freeze)
2026-12-21T18:22:03+05:30 aquib N: Revised before approval for D-152: plans work for music as in Iris (shared Access model rules with fallback, account_limit for renders at once, price rules); music_limits only renders a day, song length, freeze; three music-tier features.
2026-12-21T18:26:04+05:30 aquib N: status: open -> approved
2026-12-21T19:14:06+05:30 aquib N: linked decision D-153 (Omni is music's floor: music uses gemini-omni-1.2-flash even when Access locks it, never refuses a render for a locked model)
2026-12-21T19:14:18+05:30 aquib N: linked decision D-154 (Omni is music's floor: music uses gemini-omni-1.2-flash even when Access locks it, never refuses a render for a locked model)
2026-12-21T19:14:18+05:30 aquib N: Settled with iris (D-154): Omni is the last fallback and used even if Access locks it; never refuse for a locked model or quality. The contract api-music-wallet.md is updated to match.
2026-12-22T00:55:49+05:30 aquib N: status: approved -> in_progress
2026-12-22T00:55:49+05:30 aquib N: status: in_progress -> review
