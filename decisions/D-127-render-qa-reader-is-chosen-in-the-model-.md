---
id: D-127
title: Render QA reader is chosen in the model catalog (config), with Decisions available and shadowed first
date: 2026-12-08
status: active
superseded_by: 
repos: music-jetkreate-backend
tickets: JET-525, JET-526
---

## Context

D-126 chose the Gemini Decisions API for still and clip QA behind a code flag. aquib N asked for the reader to be configuration instead, so the model used for each QA check can be chosen without a code change.

## Options considered

1) A code flag per check (D-126). 2) gemini-decision-1 as a catalog model, with the QA steps reading with whatever model the catalog resolves and an optional per-step shadow model. 3) A new separate QA config bundle.

## Decision

Option 2. The catalog already resolves per step, tier and user, pins the result on each render, and publishes without a deploy, so nothing new is needed. pickTakeV1 gets its own step so the take pick stays on flash independently. Deterministic checks keep their switches and thresholds in flags.ts. The seed default stays flash with Decisions as shadow, until disagreements are compared.

## Reason

One place already answers 'which model serves this step'. A second mechanism, whether a flag or a new bundle, would be two answers that can disagree. Evidence for Decisions itself is unchanged from D-126 (JET-525: 11/13 vs 3/13 on human-labelled clips).

## Consequences

The catalog schema gains an optional per-step 'shadow' and a 'google-decisions' adapter. Switching the reader is a catalog publish, auditable like any other. Supersedes D-126.
