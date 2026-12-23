---
id: D-155
title: Clip resolution is set per quality in the model catalog and priced at its own rate
date: 2026-12-23
status: active
superseded_by: 
repos: music-jetkreate-backend
tickets: JET-597
---

## Context

Every clip filmed at a hard-coded 720p on every quality. The dev asked for 720p on Draft and Standard and 1080p on Best, for any model, controlled in one place, with credits following the size.

## Options considered

—

## Decision

The model catalog holds it: policy.resolutions per quality, limits.maxResolution per model, pricing.perSecondByResolution per size, with built-in values when absent. The size is pinned on the render at start. Seedance is not limited in code; the dev will limit it from admin after deploy.

## Reason

—

## Consequences

Omni's 1080p is an upscale and adds little detail. Best films two takes and only kept takes are charged, so the takes we absorb cost more at 1080p, most of all on Seedance (about 0.57 USD a second against 0.23).
