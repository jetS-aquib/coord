---
id: D-113
title: Each render pins its resolved model per step at start; clip and still models never change mid-render
date: 2026-12-01
status: active
superseded_by: 
repos: music-jetkreate-backend
tickets: JET-478, JET-490
---

## Context

—

## Options considered

—

## Decision

startRenderV1 stores modelSnapshot (catalog version, resolved row per step, numeric flags, buildSha) beside flagSnapshot. Fallback only on steps marked fallbackSafe (text planning); never for clip, still, frame gate or clip QA.

## Reason

Today a deploy changes apiModel/price/image model mid-song; mixing image or clip models breaks continuity; QA thresholds are per model.

## Consequences

—
