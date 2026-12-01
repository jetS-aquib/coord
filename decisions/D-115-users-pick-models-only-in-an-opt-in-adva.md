---
id: D-115
title: Users pick models only in an opt-in Advanced section with three slots; tiers remain the default
date: 2026-12-01
status: active
superseded_by: 
repos: music-jetkreate-backend, music-jetkreate-mobile
tickets: JET-487, JET-488
---

## Context

—

## Options considered

—

## Decision

Slots: assistantText, stillLook, clip. Planning and QA steps are admin-only. Clients send catalog ids, never provider ids; server validates allowed + entitlement + flag.

## Reason

Chosen by aquib N; keeps D-068's simple default while making model choice possible.

## Consequences

—
