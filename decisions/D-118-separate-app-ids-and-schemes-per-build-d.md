---
id: D-118
title: Separate app ids and schemes per build: .dev, .staging, production unchanged
date: 2026-12-01
status: active
superseded_by: 
repos: music-jetkreate-mobile, music-jetkreate-backend
tickets: JET-498, JET-499
---

## Context

Every build shared com.jetsynthesys.jetkreatemusic and scheme musicjetkreatemobile; staging replaced production on a phone and two builds would claim the sign-in return URL.

## Options considered

A) one id, EAS channels only. B) separate id + scheme + name per profile via APP_VARIANT.

## Decision

B. development .dev / musicjetkreatemobile-dev, preview .staging / musicjetkreatemobile-staging, production unchanged. Backend takes lists for the Apple audience and the jetsynth return_to allowlist.

## Reason

Side-by-side installs, no sign-in code delivered to the wrong app, Expo's documented pattern.

## Consequences

Two more App IDs (Sign in with Apple capability each), store records for staging, and env lists on each backend deployment.
