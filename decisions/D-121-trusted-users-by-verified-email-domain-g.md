---
id: D-121
title: Trusted users by verified email domain get generous launch limits, set in PostHog
date: 2026-12-02
status: active
superseded_by: 
repos: music-jetkreate-backend
tickets: JET-502
---

## Context

Public release without a paywall. Weekly video seconds (90), a platform daily spend cap ($50) and monthly generation limits apply to everyone; credits are not enforced.

## Options considered

1) Per-user quota overrides by hand. 2) A domain/email list in the launch-limits PostHog payload. 3) A PostHog flag targeted on email (cannot evaluate locally; we send no person properties). 4) A billing plan per domain (credits not enforced yet).

## Decision

Option 2: launch-limits.trusted { domains, emails, weeklyRenderSeconds 1800, monthlyGenerationLimit 500, skipDailySpendCap true }. Only a verified email counts. Domains match exactly, no subdomains. A per-user quota override still wins. Code default lists @jetsynthesys.com.

## Reason

One place the team already edits, live in ~30s, no deploy, no client change. Verification stops anyone claiming a company address on a password sign-up.

## Consequences

Trusted renders can spend past the daily cap: worst case per trusted account is its weekly seconds (~$130 of Omni). A payload trusted.domains replaces the code's list, so it must include jetsynthesys.com. Apple private-relay emails never match. When credits are enforced, map trusted users to a plan too.
