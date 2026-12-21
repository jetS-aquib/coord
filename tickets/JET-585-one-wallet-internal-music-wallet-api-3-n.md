---
id: JET-585
title: One wallet: internal music wallet API, 3 new tables, Team plan row, Atlas Music section (additive only)
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: open
created: 2026-12-21T15:17:14+05:30
updated: 2026-12-21T15:17:45+05:30
decisions: D-147
---

## Request

Make Iris the only wallet for every music render. Add an internal server-to-server API the music backend calls to link users and hold, settle, release and charge credits, plus a Music section in Atlas for music people, plans/limits and usage. Plan doc: https://claude.ai/artifact/Q7LBU3cottdK83ute6BqWw

## Understanding

Iris becomes the only money record for music. Hard rule: additive and backward compatible; no existing Iris consumer (web, Studio, chat, Partner API, Hangar, Razorpay, Atlas, sweep/cron, Music studio proxy) changes behaviour. Existing billing functions (reserveCredits, settleUsage, releaseCredits, recordAbsorbedUsage, startSubscription, ensureAccount), plan_access, flag catalog and plan lists are NOT modified; the new API calls them as-is. Assumptions: (1) Team plan inserted with status 'archived' so public lists skip it while startSubscription/changeSubscriptionPlan still assign it (they do not check status, verified accounts.ts:106, operations.ts:239). (2) Ledger keys use prefix 'mvideo:' because 'music:' is already used by ElevenLabs music (usageKey.music). (3) Free plan schedule uses existing monthly_credits set in Atlas, no new refill code. (4) Signing key = HMAC(IRIS_PARTNER_SECRET, 'music-wallet'), no new env var. (5) Freeze is music-only (music_freeze table), Iris web holds untouched. (6) Apple risk accepted by the dev: web-bought credits spendable in the iPhone app.

## Plan

1. Migration 0071_music_wallet: tables music_link(music_user_id PK, iris_user_id FK user cascade, source, created_at), music_freeze(user_id PK FK, reason, frozen_by, created_at), music_plan_limits(plan_id PK FK billing_plan, locked, max_tier, max_duration, max_per_day, max_concurrent, updated_by, updated_at); insert plan_team (archived, no price); seed limits for free and team; UsageSurface += 'music' (type only).
2. lib/music-wallet/{auth,service}.ts + app/api/internal/music/{users/ensure,users/unlink,account,hold,settle,charge,release,freeze,ledger}/route.ts (HMAC + ts, zod, 404 when secret unset, keys must start mvideo:).
3. settle/charge never go negative: release extra keys, settleUsage; on InsufficientCreditsError settle at held list amount; else recordAbsorbedUsage; uncollected in usage_event.meta. Every response read back by key (idempotent replays).
4. lib/studio/recovery.ts releaseOrphanedHolds: add idempotency_key NOT LIKE 'mvideo:%'; new releaseStaleMusicHolds (7 days) at the end of /api/studio/sweep in its own try/catch.
5. lib/music-studio/server.ts handshake: add optional irisUserId, emailVerified to the signed body; rail copy says one balance only when billing/me returns wallet:'iris'.
6. Atlas Music group: people list, person page (award/deduct/change plan via existing actions, new freeze action), plans & limits editor (music_plan_limits, audited), usage page (surface music: charged, cost, margin, uncollected, stale holds).
7. Contract .coord/contracts/api-music-wallet.md (owner iris).
8. Regression gate: typecheck, existing tests, build; no-diff checks on plan lists, unlockPhrase, Studio/chat/Partner/Razorpay hold+settle, sweep.

## Reason

Music has its own wallet, plans and admin; one person gets two balances. No real music users yet, so merging now costs nothing to migrate.

## Related files

apps/iris/lib/db/migrations/0071_music_wallet.sql, apps/iris/lib/db/schema.ts, apps/iris/lib/music-wallet/*, apps/iris/app/api/internal/music/*, apps/iris/lib/studio/recovery.ts, apps/iris/lib/music-studio/server.ts, apps/iris/components/music-studio/music-rail.tsx, apps/iris/app/atlas/music/*, apps/iris/app/atlas/layout.tsx

## Acceptance criteria

Existing Iris flows unchanged (regression gate passes). Music backend can link a user, hold, settle, release, charge and read ledger by key, idempotently. Balance never negative; uncollected recorded. Atlas Music shows people, renders, holds, limits and usage; award/deduct/change plan/freeze work and are audited.

## Test steps

—

## Thread
2026-12-21T15:17:14+05:30 aquib N: created ticket, status: - -> open
2026-12-21T15:17:45+05:30 aquib N: linked decision D-147 (One platform wallet: Iris ledger pays every music render; Atlas manages music money and people)
