---
id: D-139
title: Lip sync is measured, not judged: av-offset gates sync, sung blocks are filmed as long takes, and the engine is a resolver step (Seedance now, Kling later)
date: 2026-12-18
status: active
superseded_by: 
repos: music-jetkreate-backend, video-processing-backend
tickets: JET-568, JET-566
---

## Context

JET-560 full render: Gemini passed 18 of 23 singing shots, the words still missed. Gemini watches at a low frame rate; a 0.1 s early shot scored 7/10.

## Options considered

Keep tuning prompts and the Gemini check; add a paid dubbing model now (Kling/Sync); measure offset and fix timing, keep Seedance.

## Decision

Measure the mouth-to-vocal offset (JET-566) and gate on |offset| <= 80 ms; film each sung block as one long Seedance take the edit cuts into; lipSync is a model-resolver step with 'seedance-native' as the only engine.

## Reason

The 5 s probe scored 9/10, so the model can sing; the loss is in our timing. A number tells offset from drift from mis-mouthing. Takes mean one offset per block instead of per shot.

## Consequences

Kling or another lip-sync model is later one adapter plus a catalog row, as a repair pass on takes that fail the gate. clip.sync is a new additive field.
