---
id: JET-585
title: Iris owns music billing: internal music wallet API returning plan Access rules, music_link + music_limits, three music-tier features (additive only)
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: review
created: 2026-12-21T15:17:14+05:30
updated: 2026-12-21T19:14:18+05:30
decisions: D-147, D-150, D-151, D-152, D-153, D-154
---

## Request

Iris owns music billing and plans work for music exactly as they do for Studio (D-152): shared Plans → Access model rules, queue limits and price rules. Add an internal API the music backend calls to link users, read balance + plan rules, and hold, settle, release and charge; add only what Iris lacks (renders a day, song length, freeze, music qualities). Plan doc: https://claude.ai/artifact/Q7LBU3cottdK83ute6BqWw

## Understanding

Hard rule: additive and backward compatible; no existing Iris consumer changes behaviour. Not modified: quoteCredits, reserveCredits, settleUsage, releaseCredits, recordAbsorbedUsage, startSubscription, ensureAccount, issueGrant, creditsForUsd, plan_access table and its existing rows, resolvePlanAccess, queue limits, plan lists. Assumptions: (1) music's model ids (gemini-omni-1.2-flash, dreamina-seedance-2-5-260628, gemini-3.1-flash-image) are already in Iris's catalog, so their Access rows apply to music as they are; (2) renders at once = billing_plan.max_concurrent_videos with account_limit override; (3) price: music sends USD cost + model; dims {kind:'video', provider:'jetkreate-music', model:<api model>} plus tier so a hero premium is a price rule; (4) new lockable features music-tier-demo/standard/hero in the flag catalog, open on every plan; (5) music_limits: per plan or person: max_per_day, max_song_seconds (null = whole song), locked, note; seeded per plan (free 3/day, others 10/day, no song cap); (6) new user lands on Iris default plan with starter credits unless skipStarter; (7) keys 'mvideo:'; signing key HMAC(IRIS_PARTNER_SECRET,'music-wallet'); (8) Apple risk accepted.

## Plan

1. Migration 0071_music_wallet: music_link(music_user_id PK, iris_user_id FK user cascade, source, created_at); music_limits(id PK, plan_id FK billing_plan cascade NULL, user_id FK user cascade NULL, CHECK exactly one, max_per_day int, max_song_seconds int, locked bool default false, note, updated_by, updated_at; unique per plan_id / user_id); seed one row per plan. UsageSurface += 'music' (type only).
2. Flag catalog: music-tier-demo, music-tier-standard, music-tier-hero (lockable group, default on) so they show in Atlas → Plans → Access → Features.
3. lib/music-wallet/{auth,service}.ts + app/api/internal/music/{users/ensure,users/unlink,account,hold,settle,charge,release,ledger}/route.ts (HMAC + ts, zod, 404 when secret unset, keys must start mvideo:).
4. account returns {available, held, plan:{key,name,monthlyCredits}, periodEnd, factor, access:{models:{<id>:{locked,maxTier,maxDuration}}, lockedFeatures}, maxConcurrentVideos (account_limit over plan), music:{maxPerDay,maxSongSeconds,locked} (person over plan), catalog:[model ids known]} using loadAccessCatalog/resolvePlanAccess unchanged (admins: same as their plan, no lock bypass for music).
5. hold {key, costUsd ceiling, model, tier}: list = creditsForUsd(costUsd), reserveCredits. settle/charge {costUsd}: release extra keys, settleUsage; on InsufficientCreditsError settle at held; else recordAbsorbedUsage; uncollected in meta; read back by key.
6. users/ensure: verified email only; link by music_user_id else by email/insert; startSubscription(default, skipStarter) only when none.
7. Atlas: 'Music' panel on plan page and person page for music_limits (renders a day, longest song, freeze with reason), audited. Model rules, qualities, renders at once and pricing use existing Access, plan, account limit and Pricing screens.
8. recovery.ts releaseOrphanedHolds skips 'mvideo:%'; releaseStaleMusicHolds (7 days) at the end of /api/studio/sweep in its own try/catch.
9. music-studio handshake: optional irisUserId, emailVerified; rail copy one balance only when billing/me has wallet:'iris'.
10. Contract .coord/contracts/api-music-wallet.md (owner iris).
11. Regression gate: typecheck, tests, build; no-diff on plan lists, Access grid for existing rows, Studio/chat/Partner/Razorpay hold+settle, sweep, Atlas pages.

## Reason

Music has its own wallet, plans and admin; one person gets two balances. No real music users yet, so merging now costs nothing to migrate.

## Related files

apps/iris/lib/db/migrations/0071_music_wallet.sql, apps/iris/lib/db/schema.ts, apps/iris/lib/flags/catalog.ts, apps/iris/lib/music-wallet/*, apps/iris/app/api/internal/music/*, apps/iris/app/atlas/plans/*, apps/iris/app/atlas/customers/*, apps/iris/lib/studio/recovery.ts, apps/iris/app/api/studio/sweep/route.ts, apps/iris/lib/music-studio/server.ts, apps/iris/components/music-studio/music-rail.tsx

## Acceptance criteria

Existing Iris flows unchanged (regression gate). The account call reflects Access edits, account_limit and music_limits on the very next call. Music can link, hold, settle, release, charge and read the ledger by key, idempotently; never negative. Locking Seedance 2.5 on Free in Access, or locking music-tier-hero, changes what music offers that plan; a price rule on the music model changes what a render costs.

## Test steps

Iris commit 37e4a9c6. Run against a Neon branch, not production.

1. In apps/iris: `pnpm db:migrate`, then `pnpm dev`. Check that `music_limits` has one row per plan: 3 a day on Free, 10 on paid plans.
2. Open Atlas → Plans → Access. A "Music qualities" group lists Music demo, standard and hero, included on every plan. Seedance 2.5 is locked on Free.
3. Open Atlas → Plans → Free → Pricing. A music limits card shows 3 renders a day. Edit it, freeze it with a note and save; the card updates and the change is audited. The same card appears on a customer's Pricing tab, with a reset.
4. Send signed calls to `/api/internal/music/*` (signing is in the contract). Expected results:
   - Unsigned → 401. Unlinked → 404 `not_linked`. `users/ensure` with an unverified email → 422; with a verified one → a Free user with 50 credits, and the same user on a repeat call.
   - `hold` $0.50 → 50 held, and a repeat doesn't hold more. `settle` $0.30 → 30 charged and the hold released; a repeat doesn't charge twice.
   - `hold` $1000 → 402. `settle` $1000 → charges what's left, the rest goes in `uncollected`, the balance is 0 and never negative.
   - A key without `mvideo:` → 400. After `users/unlink`, `account` → 404.
   (Run by aquib N on 2026-12-21 against branch ep-crimson-thunder-auqo30za: all 23 checks passed.)
5. Regression: `pnpm --filter iris test:billing`, `test:studio` and `test:atlas` pass, and Studio renders and charges as before.

## Thread
2026-12-21T15:17:14+05:30 aquib N: created ticket, status: - -> open
2026-12-21T15:17:45+05:30 aquib N: linked decision D-147 (One platform wallet: Iris ledger pays every music render; Atlas manages music money and people)
2026-12-21T17:28:28+05:30 aquib N: linked decision D-150 (Unified wallet first: Iris holds and charges every music render; plans, limits, Team and freeze stay in music)
2026-12-21T17:29:04+05:30 aquib N: Revised before approval for D-150: one wallet only. Plans, limits, Team (PostHog) and freeze stay in music; no plan_team, music_plan_limits, music_freeze or Atlas Music pages in this step.
2026-12-21T18:02:07+05:30 aquib N: linked decision D-151 (Iris owns all music billing: plans, credits, price and per-plan/per-person music limits; music keeps cost measurement and safety switches)
2026-12-21T18:02:49+05:30 aquib N: Revised before approval for D-151: Iris owns plans, credits, price (music sends USD cost) and music limits (music_limits: all tiers on every plan, length configurable, per-person rows for Team/freeze). Shared server not switched while the Apple review build depends on it.
2026-12-21T18:21:26+05:30 aquib N: linked decision D-152 (Music uses Iris plans as Studio does: shared Plans → Access model rules, queue limits and price rules; music_limits only for renders a day, song length and freeze)
2026-12-21T18:22:02+05:30 aquib N: Revised before approval for D-152: plans work for music as in Iris (shared Access model rules with fallback, account_limit for renders at once, price rules); music_limits only renders a day, song length, freeze; three music-tier features.
2026-12-21T18:25:59+05:30 aquib N: status: open -> approved
2026-12-21T18:39:13+05:30 aquib N: Built in iris (uncommitted, awaiting commit OK). Deviations from the plan: (1) Assumption 1 half-true: Seedance 2.5 and Nano Banana 2 are in Iris's catalog, but gemini-omni-1.2-flash is not, so it never shows in Access and is never locked; it is the fallback every plan has. (2) Tier is NOT a price dim: RateDims is kind/provider/model and pricing stays unmodified, so tier goes in usage feature + meta. A hero premium is a rule on provider jetkreate-music + the hero model. Say if you want tier as a price dim (needs a rate-rules change). (3) account returns 'factors' per music model instead of one 'factor', because factor depends on the model. (4) One catch-all route app/api/internal/music/[...op] instead of eight route files. Same paths. (5) The 7-day music hold release is a step in runRecoverySweep (isolated like the others) rather than in the sweep route. (6) Handshake sends irisUserId only. Iris's viewer has no emailVerified field, and Iris-signed handshakes are already trusted for email. (7) Atlas Music card sits on the plan and customer Pricing tabs, next to queue terms. (8) Never negative: when cost is more than hold plus balance, the usage row's cost_usd is the capped cost; the real cost is in meta.realCostUsd. Contract: .coord/contracts/api-music-wallet.md
2026-12-21T19:01:39+05:30 aquib N: Correction to my earlier note, point 1: gemini-omni-1.2-flash IS in Iris's catalog (lib/providers/google/models.ts). It shows in Access → Video with an 'Up to 720p' ceiling on every plan. All three music models follow Access. Omni is open everywhere today but can be locked; contract updated: if every candidate is locked, music refuses with a reason.
2026-12-21T19:10:20+05:30 aquib N: status: approved -> in_progress
2026-12-21T19:10:20+05:30 aquib N: status: in_progress -> review — Built and committed in iris 37e4a9c6. The signed API smoke test passed 23/23 on Neon branch ep-crimson-thunder-auqo30za. Before deploy: production has drizzle migrations newer than git; 0071 is restamped so it applies after them.
2026-12-21T19:14:06+05:30 aquib N: linked decision D-153 (Omni is music's floor: music uses gemini-omni-1.2-flash even when Access locks it, never refuses a render for a locked model)
2026-12-21T19:14:18+05:30 aquib N: linked decision D-154 (Omni is music's floor: music uses gemini-omni-1.2-flash even when Access locks it, never refuses a render for a locked model)
2026-12-21T19:14:18+05:30 aquib N: Contract changed (D-154 supersedes D-153 recorded without its body): Omni is music's floor; music uses it even if Access locks it and never refuses a render for a locked model. Use music_limits to stop music. Comment in lib/music-wallet/service.ts.
