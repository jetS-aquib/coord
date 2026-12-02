---
id: D-120
title: Seedance 2.5 onboarded as a preview clip model; 1.5 Pro dropped
date: 2026-12-02
status: active
superseded_by: 
repos: music-jetkreate-backend
tickets: JET-492
---

## Context

D-116 approved Seedance after the App Store release, after tuning. Seedance 1.5 Pro's endpoint is closed on our BytePlus account (ClosedEndpoint, 2026-12-02). The probe on Seedance 2.5 (4 clips, 2 real shots) scored 2.35-2.64 on the opening seam, better than Omni's 2.6-3.3, and Omni's pin wording did as well as a new one. It took 23-50 s per second of output (Omni 5.3) and costs $0.231/s (Omni $0.07).

## Options considered

1) Offer it to everyone as an active model. 2) Preview: only people inside the model-seedance-2-5 rollout, through the Advanced clip slot. 3) Keep Omni only.

## Decision

Option 2. Seedance 2.5 is in the built-in catalog, allowed for render.clip as preview, Omni stays the default for every tier. No pinStartInstruction (Omni's wording is used); seamThreshold 9.0, Omni's, because no bad opening was seen to place a split. secondsPerOutputSecond set to 30. Rate card prices it at cost ($0.231/s). Only 2.5 is kept; 1.5 Pro is removed from the v1 registry.

## Reason

It opens on its still at least as well as Omni, but it is 3.3x the price and several times slower, so it is something to try, not a default. Preview fails closed: nobody gets it until the rollout flag is turned on for them.

## Consequences

Every server that publishes the seed catalog needs BYTEPLUS_API_KEY, or the publish is refused. A song on Seedance renders much slower than on Omni. The seam threshold rests on 4 good clips; revisit it once preview renders produce bad openings.
