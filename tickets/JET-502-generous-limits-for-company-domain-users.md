---
id: JET-502
title: Generous limits for company-domain users, controlled from PostHog (launch-limits.trusted)
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: done
created: 2026-12-02T16:57:00+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: D-121
closed: 2026-12-07
---

## Request

Public release has no paywall. Keep strict limits for the public and give our own people (verified emails on company domains like jetsynthesys.com, plus named testers) generous limits, with the domain list editable in PostHog.

## Understanding

Weekly video seconds (launch-limits.weeklyRenderSeconds, 90), the platform daily spend cap (dailySpendUsd, $50) and the 50/month generation limit already apply to everyone in production; credits are recorded but not enforced, so they block nothing. Assumptions: trusted = verified email on a listed domain (exact, no subdomains) or a listed email; trusted get 1800s/week, 500/month per generation type, and skip the daily spend cap (dev's choice); a per-user quota override still wins; PostHog down = code defaults, which list @jetsynthesys.com. Credits/plans unchanged until billing is enforced.

## Plan

1. flags.launch.trusted { domains, emails, weeklyRenderSeconds, monthlyGenerationLimit, skipDailySpendCap }, overridable in the launch-limits payload.
2. isTrustedV1(userId): verified email matched against the list.
3. Use it in checkRenderLimitV1 (weekly seconds, skip spend cap), renderAllowanceV1, getUserEffectiveLimits (monthly per type).
4. trusted on limit_hit and the allowance response.
5. Tests; decision record.

## Reason

Abuse after release could burn money; the team must not be stuck on the public 90s/week or locked out by the platform-wide daily spend cap.

## Related files

src/middleware/generationLimiter.ts, src/config/flags.ts, src/middleware/launchLimits.test.ts, src/config/releaseCheck.test.ts

## Acceptance criteria

A verified @jetsynthesys.com user can render past 90s/week (up to 1800s) and while the daily spend cap is hit; an unverified or other-domain user cannot; adding a domain in PostHog takes effect without a deploy.

## Test steps

1. On staging (limits enforced), sign in with a verified @jetsynthesys.com Google account and a plain Gmail account.
2. POST /api/v1/music-videos/estimate with each: the company account's `allowance` shows allowanceSeconds 1800 and trusted true; the Gmail one shows the public weeklyRenderSeconds and trusted false.
3. In PostHog set launch-limits.dailySpendUsd to 0 and wait ~30s: the company account can still start a render, the Gmail one gets 503 `capacity`. Put the value back.
4. Add the Gmail address to launch-limits.trusted.emails (keep @jetsynthesys.com in domains); after ~30s its allowance shows trusted true.

## Thread
2026-12-02T16:57:00+05:30 aquib N: created ticket, status: - -> open
2026-12-02T16:57:06+05:30 aquib N: linked decision D-121 (Trusted users by verified email domain get generous launch limits, set in PostHog)
2026-12-02T17:41:20+05:30 aquib N: Follow-up: trusted users also get the Team credits plan (JET-503, D-122) through launch-limits.trusted.planId.
2026-12-02T17:41:33+05:30 aquib N: Follow-up: trusted users also get the Team credits plan (JET-504, D-122) through launch-limits.trusted.planId.
2026-12-02T17:48:05+05:30 aquib N: status: open -> approved
2026-12-02T17:49:44+05:30 aquib N: status: approved -> in_progress
2026-12-02T17:49:44+05:30 aquib N: status: in_progress -> review
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
