---
id: D-123
title: While credits are enforced, the plan's credits are the only per-user allowance; weekly seconds switch off
date: 2026-12-02
status: active
superseded_by: 
repos: music-jetkreate-backend
tickets: JET-504
---

## Context

With D-122 two per-user caps existed: plan credits (admin) and launch-limits.weeklyRenderSeconds (PostHog). Raising a user's allowance meant changing both and converting credits to seconds.

## Options considered

1) Keep both and document the conversion. 2) Derive seconds from credits. 3) Skip the seconds cap while credits are enforced.

## Decision

Option 3. checkRenderLimitV1 skips weekly seconds when settings.billingEnforced; the estimate's allowance is { unlimited: true } then. The platform daily spend cap, renders-enabled and signup switches stay. With credits not enforced (or no database), seconds apply as before.

## Reason

One knob per user (credits in admin plans), one platform ceiling (dailySpendUsd in PostHog).

## Consequences

launch-limits.weeklyRenderSeconds and trusted.weeklyRenderSeconds do nothing while credits are enforced. The app shows credits, not a seconds allowance.
