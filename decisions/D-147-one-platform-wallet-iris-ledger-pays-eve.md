---
id: D-147
title: One platform wallet: Iris ledger pays every music render; Atlas manages music money and people
date: 2026-12-21
status: superseded
superseded_by: D-150
repos: iris, music-jetkreate-backend, music-jetkreate-web
tickets: JET-585, JET-586, JET-587
---

## Context

Music and Iris had separate wallets, plans and consoles. The 2026-12-14 handshake doc planned approach 2 (Iris pays only Iris-started renders) then approach 5. No real music users yet, so migration is free now. Plan: https://claude.ai/artifact/Q7LBU3cottdK83ute6BqWw

## Options considered

Approach 2 first (switch + per-render wallet pin + two wallets for a while): rejected, double code paths. New refill columns/hidden column/auto_email_domains: rejected, existing columns and archived status cover it. Music keeps receipt ledger: rejected, two money copies drift.

## Decision

Go straight to approach 5. Iris is the only money record; music keeps references (hold keys, amounts Iris returned). Iris written first with deterministic mvideo: keys, responses read back by key; balance never negative (cap, record uncollected). Markup only in Iris price rules; music rate card = provider cost. Free uses existing monthly_credits; Team = archived plan_team assigned on first link for isTrustedV1 emails. Music limits in music_plan_limits; freeze is music-only. Iris changes strictly additive: core billing functions unmodified. Apple risk accepted (web-bought credits spendable in the app before IAP).

## Reason

—

## Consequences

Iris becomes a hard dependency for new music renders (503 wallet_unavailable when down). Music spend shows in Iris balance and usage. A list-scope any-provider price rule also hits music. Music admin money screens retire.
