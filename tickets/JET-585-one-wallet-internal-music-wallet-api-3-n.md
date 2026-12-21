---
id: JET-585
title: Unified wallet: internal music wallet API, music_link table, sweep skips mvideo: holds (additive only)
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: open
created: 2026-12-21T15:17:14+05:30
updated: 2026-12-21T17:28:28+05:30
decisions: D-147, D-150
---

## Request

Make Iris's credit ledger the only wallet for every music render. Add an internal server-to-server API the music backend calls to link users and hold, settle, release and charge credits. Plans, limits, Team and freeze stay in music for now (D-150). Plan doc: https://claude.ai/artifact/Q7LBU3cottdK83ute6BqWw

## Understanding

Iris becomes the only money record for music. Hard rule: additive and backward compatible; no existing Iris consumer (web, Studio, chat, Partner API, Hangar, Razorpay, Atlas, sweep/cron, Music studio proxy) changes behaviour. Existing billing functions (quoteCredits, reserveCredits, settleUsage, releaseCredits, recordAbsorbedUsage, startSubscription, ensureAccount, issueGrant), plan_access, plans and plan lists are NOT modified; the new API calls them as-is. Assumptions: (1) ledger keys use prefix 'mvideo:' because 'music:' is already used by ElevenLabs music (usageKey.music); (2) a new music user lands on Iris's default plan (Free) and gets its starter credits unless music says skipStarter (abuse check); (3) extra credits for a person = existing Atlas award; (4) signing key = HMAC(IRIS_PARTNER_SECRET, 'music-wallet'), no new env var; (5) no plan_team, music_plan_limits, music_freeze or Atlas Music pages in this step; music usage shows in existing Atlas pages via usage_event surface 'music'; (6) Apple risk accepted.

## Plan

1. Migration 0071_music_wallet: table music_link(music_user_id PK, iris_user_id FK user cascade, source, created_at). UsageSurface += 'music' (type only).
2. lib/music-wallet/{auth,service}.ts + app/api/internal/music/{users/ensure,users/unlink,account,hold,settle,charge,release,ledger}/route.ts (HMAC + ts, zod, 404 when secret unset, keys must start mvideo:). account returns {available, held, plan:{key,name,monthlyCredits}, periodEnd, factor}.
3. users/ensure: verified email only; find by music_user_id, else user by email or insert; insert link on conflict do nothing and re-read; startSubscription(default plan, skipStarter) only when the account has no subscription.
4. settle/charge never go negative: release extra keys, settleUsage; on InsufficientCreditsError settle at the held list amount; else recordAbsorbedUsage; uncollected in usage_event.meta. Every response read back by key (idempotent replays).
5. lib/studio/recovery.ts releaseOrphanedHolds: add idempotency_key NOT LIKE 'mvideo:%'; new releaseStaleMusicHolds (7 days) at the end of /api/studio/sweep in its own try/catch.
6. lib/music-studio/server.ts handshake: add optional irisUserId, emailVerified to the signed body; music rail copy says one balance only when billing/me returns wallet:'iris'.
7. Contract .coord/contracts/api-music-wallet.md (owner iris).
8. Regression gate: typecheck, existing tests, build; no-diff checks on plan lists, Studio/chat/Partner/Razorpay hold+settle, sweep.

## Reason

Music has its own wallet, plans and admin; one person gets two balances. No real music users yet, so merging now costs nothing to migrate.

## Related files

apps/iris/lib/db/migrations/0071_music_wallet.sql, apps/iris/lib/db/schema.ts, apps/iris/lib/music-wallet/*, apps/iris/app/api/internal/music/*, apps/iris/lib/studio/recovery.ts, apps/iris/app/api/studio/sweep/route.ts, apps/iris/lib/music-studio/server.ts, apps/iris/components/music-studio/music-rail.tsx

## Acceptance criteria

Existing Iris flows unchanged (regression gate passes). Music backend can link a user, hold, settle, release, charge and read the ledger by key, idempotently. Balance never negative; uncollected recorded. Music renders appear in the person's Iris balance and usage; an Atlas award shows up in the music app.

## Test steps

—

## Thread
2026-12-21T15:17:14+05:30 aquib N: created ticket, status: - -> open
2026-12-21T15:17:45+05:30 aquib N: linked decision D-147 (One platform wallet: Iris ledger pays every music render; Atlas manages music money and people)
2026-12-21T17:28:28+05:30 aquib N: linked decision D-150 (Unified wallet first: Iris holds and charges every music render; plans, limits, Team and freeze stay in music)
2026-12-21T17:29:04+05:30 aquib N: Revised before approval for D-150: one wallet only. Plans, limits, Team (PostHog) and freeze stay in music; no plan_team, music_plan_limits, music_freeze or Atlas Music pages in this step.
