---
id: D-134
title: Feature flags only gate user-facing availability; quality and prompt fixes ship directly
date: 2026-12-15
status: active
superseded_by: 
repos: music-jetkreate-backend, iris
tickets: JET-540, JET-541, JET-542, JET-543, JET-533, JET-544
---

## Context

Render flags had grown into per-fix comparison switches (realism, extras, motionPins, shotCraft...). No real users today.

## Options considered

a) every change behind a flag; b) flags only for whether a feature is offered

## Decision

b. New flags only for user-facing features: referencesUpload, coDirect, qaShowcase. Prompt, model and QA-check changes ship without flags; compare by rendering the old commit vs the new one.

## Reason

Dev's call 2026-12-15: avoid polluting flags; safe to experiment while there are no real users.

## Consequences

JET-533 drops render-qa-v2/render-continuity flags. Existing quality flags stay until someone removes them deliberately. Revisit when real users arrive.
