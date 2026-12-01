---
id: D-116
title: Seedance (BytePlus) clips onboarded after the App Store release, as a backend-only deploy
date: 2026-12-01
status: active
superseded_by: 
repos: music-jetkreate-backend
tickets: JET-491, JET-492
---

## Context

The v1 pipeline is Google-only by design (clip adapter: Omni only). A BytePlus clip adapter now fits the start/status interface from JET-489.

## Options considered

Build it before the App Store release; build it after the release; stay Google-only.

## Decision

Lift Google-only for clips, but only after the App Store release (planned 2026-12-02). Adapter first (JET-491), then the paid tuning renders (JET-492).

## Reason

Nothing goes into the release that isn't needed for it. The model choice is server-side (catalog + adapter), so Seedance needs no app release.

## Consequences

Until JET-491 ships, any catalog that names Seedance for render.clip is refused.
