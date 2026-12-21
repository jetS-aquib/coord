---
id: JET-585
title: Iris owns music billing: internal music wallet API, music_link + music_limits tables, Atlas Music limits panels (additive only)
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: open
created: 2026-12-21T15:17:14+05:30
updated: 2026-12-21T18:02:07+05:30
decisions: D-147, D-150, D-151
---

## Request

Iris becomes the one owner of music billing: credits, price, plans and music limits (D-151). Add an internal server-to-server API the music backend calls to link users, read balance + plan + limits, and hold, settle, release and charge. Add per-plan and per-person music limits editable in Atlas. Plan doc: https://claude.ai/artifact/Q7LBU3cottdK83ute6BqWw

## Understanding

Hard rule: additive and backward compatible; no existing Iris consumer (web, Studio, chat, Partner API, Hangar, Razorpay, Atlas, sweep/cron, Music studio proxy) changes behaviour. quoteCredits, reserveCredits, settleUsage, releaseCredits, recordAbsorbedUsage, startSubscription, ensureAccount, issueGrant, creditsForUsd, plan_access, queue limits and plan lists are NOT modified. Assumptions: (1) price: music sends provider cost in USD; Iris converts with creditsForUsd + price rules; music dims {kind:'video', provider:'jetkreate-music', model:'music-video:<tier>'}, so a hero premium is an ordinary price rule; (2) music_limits is a separate table, not plan_access (plan_access would need music in Studio's model catalog); (3) defaults: every plan allows demo, standard and hero, max_duration null = whole song; per day / at once seeded from today's music values (free 3/1, other plans 10/1), all editable; (4) Team/VIP/testers and freeze = person rows set in Atlas; (5) new music user lands on Iris's default plan with its starter credits unless music says skipStarter; (6) ledger keys prefix 'mvideo:' ('music:' is ElevenLabs); (7) signing key = HMAC(IRIS_PARTNER_SECRET, 'music-wallet'); (8) Apple risk accepted.

## Plan

1. Migration 0071_music_wallet: music_link(music_user_id PK, iris_user_id FK user cascade, source, created_at); music_limits(id PK, plan_id FK billing_plan cascade NULL, user_id FK user cascade NULL, exactly one set (CHECK), allowed_tiers text[], max_duration int, max_per_day int, max_concurrent int, locked bool default false, note, updated_by, updated_at; unique per plan_id and per user_id). Seed a row per existing plan. UsageSurface += 'music' (type only).
2. lib/music-wallet/{auth,service,limits}.ts + app/api/internal/music/{users/ensure,users/unlink,account,hold,settle,charge,release,ledger}/route.ts (HMAC + ts, zod, 404 when secret unset, keys must start mvideo:). account returns {available, held, plan:{key,name,monthlyCredits}, periodEnd, factor, limits:{allowedTiers,maxDuration,maxPerDay,maxConcurrent,locked}} with person row over plan row, field by field.
3. hold takes {key, costUsd ceiling, tier}: list = creditsForUsd(costUsd), then reserveCredits. settle/charge take costUsd: release extra keys, settleUsage; on InsufficientCreditsError settle at the held amount; else recordAbsorbedUsage; uncollected in usage_event.meta; every response read back by key.
4. users/ensure: verified email only; by music_user_id, else user by email or insert; link insert on conflict do nothing + re-read; startSubscription(default plan, skipStarter) only when no subscription.
5. Atlas: 'Music limits' panel on the plan page and on the person page (tiers checkboxes, max length, per day, at once, freeze with reason); audited in atlas_audit. Music usage visible on existing usage pages (surface music).
6. lib/studio/recovery.ts releaseOrphanedHolds skips 'mvideo:%'; new releaseStaleMusicHolds (7 days) at the end of /api/studio/sweep in its own try/catch.
7. lib/music-studio/server.ts handshake: optional irisUserId, emailVerified; rail copy says one balance only when billing/me has wallet:'iris'.
8. Contract .coord/contracts/api-music-wallet.md (owner iris).
9. Regression gate: typecheck, tests, build; no-diff checks on plan lists, plan_access, Studio/chat/Partner/Razorpay hold+settle, sweep, existing Atlas pages.

## Reason

Music has its own wallet, plans and admin; one person gets two balances. No real music users yet, so merging now costs nothing to migrate.

## Related files

apps/iris/lib/db/migrations/0071_music_wallet.sql, apps/iris/lib/db/schema.ts, apps/iris/lib/music-wallet/*, apps/iris/app/api/internal/music/*, apps/iris/app/atlas/plans/*, apps/iris/app/atlas/customers/*, apps/iris/lib/studio/recovery.ts, apps/iris/app/api/studio/sweep/route.ts, apps/iris/lib/music-studio/server.ts, apps/iris/components/music-studio/music-rail.tsx

## Acceptance criteria

Existing Iris flows unchanged (regression gate). Music can link a user, read balance/plan/limits, hold, settle, release, charge and read the ledger by key, idempotently. Balance never negative; uncollected recorded. Changing a plan's or person's music limits in Atlas changes what music allows on the next render; buying Pro changes limits immediately; a music price rule changes what a render costs.

## Test steps

—

## Thread
2026-12-21T15:17:14+05:30 aquib N: created ticket, status: - -> open
2026-12-21T15:17:45+05:30 aquib N: linked decision D-147 (One platform wallet: Iris ledger pays every music render; Atlas manages music money and people)
2026-12-21T17:28:28+05:30 aquib N: linked decision D-150 (Unified wallet first: Iris holds and charges every music render; plans, limits, Team and freeze stay in music)
2026-12-21T17:29:04+05:30 aquib N: Revised before approval for D-150: one wallet only. Plans, limits, Team (PostHog) and freeze stay in music; no plan_team, music_plan_limits, music_freeze or Atlas Music pages in this step.
2026-12-21T18:02:07+05:30 aquib N: linked decision D-151 (Iris owns all music billing: plans, credits, price and per-plan/per-person music limits; music keeps cost measurement and safety switches)
2026-12-21T18:02:49+05:30 aquib N: Revised before approval for D-151: Iris owns plans, credits, price (music sends USD cost) and music limits (music_limits: all tiers on every plan, length configurable, per-person rows for Team/freeze). Shared server not switched while the Apple review build depends on it.
