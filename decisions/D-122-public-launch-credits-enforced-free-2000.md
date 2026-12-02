---
id: D-122
title: Public launch: credits enforced; Free 2000/week and 1500/day; Team plan by verified company domain; windows in each user's timezone
date: 2026-12-02
status: active
superseded_by: 
repos: music-jetkreate-backend, music-jetkreate-mobile
tickets: JET-504, JET-505
---

## Context

D-100 was a soft launch: credits recorded, nothing refused. Staging had no plans published, so everyone got the testing fallback of 12,500 a day. The app goes public with no paywall.

## Options considered

1) Keep credits soft and rely on launch-limits seconds. 2) Enforce credits with a modest public plan and a team plan chosen from the PostHog trusted list. 3) A plan per user set by hand in admin.

## Decision

Option 2. Code fallback: billingEnforced true; free = 2000 grant, top-up to 2000 weekly, 1500/day, 3 renders/day, 90s; trusted (Team) = 12,500/day. Trusted users (D-121 list, verified email) default to launch-limits.trusted.planId; an admin-set plan wins. Windows use the user's own zone from X-Timezone, set once; Asia/Kolkata until the app sends it. Plans are changed by publishing in admin Money > Config > plans.

## Reason

Credits are what the app shows; making them the real limit means one number people see and one that stops spend. Launch-limits stays the backstop (platform cap, weekly seconds).

## Consequences

Existing balances (up to 12,500) are left to spend down. A zone is set once, so travellers keep their first zone. An environment with plans already published keeps those: publish the new values there. accountV1 now reads the user and PostHog on each call (one indexed query).
