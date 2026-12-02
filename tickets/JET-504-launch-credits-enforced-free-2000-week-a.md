---
id: JET-504
title: Launch credits: enforced, Free 2000/week and 1500/day, Team plan for company domains, refills at each user's own midnight
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-02T17:41:19+05:30
updated: 2026-12-02T17:48:07+05:30
decisions: D-122
---

## Request

Make credits the real limit at public launch: enforced, a modest public plan, a generous plan for our own people chosen from the PostHog domain list, and day/week windows in each user's own timezone. Easy to change later.

## Understanding

Free: 2000 signup grant, topped up to 2000 at the start of the person's week (Monday), at most 1500 spent in one of their days, 3 renders/day, 90s max. Team (id trusted): 12,500/day as before. Billing enforced. The trusted list is D-121's launch-limits.trusted; an admin-set plan wins. Timezone comes from the app's X-Timezone header, set once; before the app sends it the plan's Asia/Kolkata is used. These are the code fallback values; any environment with plans published in the admin console uses those instead. Existing balances are left alone.

## Plan

1. seedBillingV1: free + trusted plans, billingEnforced true.
2. accountV1: trusted users default to launch-limits.trusted.planId.
3. CreditAccountV1.timezone from X-Timezone (valid IANA, set once); plan windows use it.
4. Mobile request for X-Timezone (and X-Device-Id).
5. Tests on real Mongo; decision D-122.

## Reason

Staging has no billing config published, so it fell back to the testing defaults: 12,500 credits a day, billing not enforced.

## Related files

src/modules/billing/seedBillingV1.ts, src/modules/billing/creditsV1.ts, src/modules/billing/billingConfigV1.ts, src/models/CreditAccountV1.ts, src/config/flags.ts, tests

## Acceptance criteria

A new public user gets 2000, cannot spend over 1500 in their day, refills to 2000 on their Monday; a verified company user gets 12,500 daily; billing refuses when out of credits.

## Test steps

—

## Thread
2026-12-02T17:41:19+05:30 aquib N: created ticket, status: - -> open
2026-12-02T17:41:33+05:30 aquib N: linked decision D-122 (Public launch: credits enforced; Free 2000/week and 1500/day; Team plan by verified company domain; windows in each user's timezone)
2026-12-02T17:48:07+05:30 aquib N: status: open -> approved
