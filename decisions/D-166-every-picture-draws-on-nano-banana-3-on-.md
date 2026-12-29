---
id: D-166
title: Every picture draws on Nano Banana 3, on every quality
date: 2026-12-29
status: active
superseded_by: 
repos: music-jetkreate-backend
tickets: JET-647
---

## Context

D-136 put standard and hero stills on Nano Banana 2 and demo on lite. Google has since released gemini-nano-banana-3.

## Options considered

1) Stay on D-136. 2) Nano Banana 3 for every quality.

## Decision

Option 2, as catalog data set from the admin, not in code. It has its own thinking price (7.50 dollars per million; 1.50 in, 30 out).

## Reason

The dev chose it after seeing the same shots side by side. About 0.05 dollars a picture with input and thinking, against 0.067 for Nano Banana 2 before its input.

## Consequences

Live on the local server only. Staging needs this code first, then the model with its three prices, tested and made live. Demo pictures cost more than on lite (about 0.05 against 0.034). Going back is making the older catalog version live.
