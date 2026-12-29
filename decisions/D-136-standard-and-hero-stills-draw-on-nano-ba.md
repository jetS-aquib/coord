---
id: D-136
title: Standard and hero stills draw on Nano Banana 2; demo stays on lite
date: 2026-12-15
status: superseded
superseded_by: D-166
repos: music-jetkreate-backend
tickets: JET-540
---

## Context

D-023 kept every still on gemini-3.1-flash-lite-image as a known ceiling on continuity. Renders now drift in identity and blend ethnicities across shots, and Google positions lite as unsuited to multi-reference identity work. The dev cleared any available Google model on 2026-12-15.

## Options considered

1) Stay on lite. 2) Nano Banana 2 (gemini-3.1-flash-image, ~$0.067/image out) on standard and hero. 3) Nano Banana Pro (gemini-3-pro-image, ~$0.134/image, slower thinking model) on hero.

## Decision

Option 2. The catalog seed's tiers map render.still to gemini-3.1-flash-image for standard and hero; demo and tier-less renders keep the step default (lite). The render's frozen model snapshot pins it, and renderCostV1 prices stills by that pinned model.

## Reason

Holding one face across a plate, portraits and ~50 stills is the job lite is weakest at. NB2 roughly doubles the stills line (about $1.2 more on a 3.5 minute standard render) against clips of ~$17. Pro's latency risks the plate deadline; revisit for hero after the 3-song comparison.

## Consequences

Standard/hero estimates and holds rise by the stills difference. A staging environment with a published models catalog needs it republished from the seed (or edited) for the tier change to apply. Revert = remove the render.still entry from the tiers.
