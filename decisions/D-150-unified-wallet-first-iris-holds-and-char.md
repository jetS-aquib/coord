---
id: D-150
title: Unified wallet first: Iris holds and charges every music render; plans, limits, Team and freeze stay in music
date: 2026-12-21
status: superseded
superseded_by: D-151
repos: iris, music-jetkreate-backend, music-jetkreate-web
tickets: JET-585, JET-586, JET-587
---

## Context

D-147 also moved music plans, limits, Team and freeze into Iris (plan_team, music_plan_limits, music_freeze, Atlas Music pages). On review the dev wants the smallest first step: one wallet, nothing else. A music-only credit pocket was considered and rejected as a second wallet under another name.

## Options considered

Keep D-147 as is (plans/limits/Team in Iris): rejected for now, more Iris surface than step one needs. Music-only allowances in Iris (music_credit_grant + holds): rejected, same two-pocket problem we are removing. Plans and limits stay in music, money only in Iris: chosen.

## Decision

Iris credit ledger is the only wallet: every music render (mobile and web) holds, settles, releases and charges there with deterministic mvideo: keys, Iris first, responses read back by key, never negative (cap, record uncollected). Music keeps its plan config (BillingConfigV1 plans) for limits only: allowed tiers, max seconds, renders per day, concurrent renders; Team stays the PostHog launch-limits trusted list; plan assignment and freeze stay in music admin. Money fields in music plans (signupGrant, refill, rollover, maxBalance, perDay/Week/Month credit caps) stop being used. Signup credits = Iris plan starter credits on first link (music abuse check decides skipStarter). Extra credits for a person = existing Atlas award. Iris changes: music_link table, internal music API, sweep skips mvideo:, 7-day stale release, handshake fields. No plan_team, music_plan_limits, music_freeze or Atlas Music pages in step one. Markup only in Iris price rules; Apple risk accepted; Iris changes strictly additive.

## Reason

Solves the actual problem (two balances) with the least new surface; plans and limits can move to Atlas later without touching money again.

## Consequences

Iris is a hard dependency for new renders (503 wallet_unavailable). Music spend shows in Iris balance and usage (usage_event surface music). Credit spend caps per day/week/month are dropped (render count caps stay). Atlas sees music usage through existing pages; a Music section is a later step. Music admin loses grant/zero but keeps plans, limits, plan assignment and freeze.
