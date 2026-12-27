---
id: D-161
title: Voice split into lead and backing is parked after a first trial, with no service code
date: 2026-12-28
status: active
superseded_by: 
repos: video-processing-backend, music-jetkreate-backend
tickets: JET-630
---

## Context

JET-630 asked for lead and backing voices as separate tracks. Two models were run on 30 s of five songs. Nobody has judged the result by ear yet.

## Options considered

Go: build it into the service now; no-go: drop it; park it and keep the trial so it can be picked up again

## Decision

Parked by the dev on 2026-12-28. No service code, no new dependency, no contract change. Lip sync silences stretches of time (JET-604) until this is picked up.

## Reason

The dev chose to come back to it later. Quality is unjudged and the licence of both models that were tried is unclear.

## Consequences

An echo under the lead's own words cannot be silenced or timed on its own. To resume: listen first, settle the licence second, measure on the 4-CPU server third; the details are in the JET-630 thread.
