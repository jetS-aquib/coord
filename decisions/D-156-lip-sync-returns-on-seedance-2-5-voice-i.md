---
id: D-156
title: Lip sync returns on Seedance 2.5: voice in a black-screen reference video, sound off; Kling or TBDub added after filming for other models later
date: 2026-12-25
status: active
superseded_by: 
repos: music-jetkreate-backend, video-processing-backend, iris
tickets: JET-568, JET-606, JET-608
---

## Context

D-138 sent an audio file and D-141 parked lip sync. December tests: 20 of 20 shots returned, 18 within 0.08 s, with the black-screen method.

## Options considered

—

## Decision

Seedance only for now, behind one Lip sync switch. The server says which models support it. Kling or TBDub follows for models like Omni; the comparison is done and good enough.

## Reason

Omni cannot hear our song. One steady switch keeps users from being confused by engine changes.

## Consequences

About 30 USD of singing shots per 4-minute song at 720p. Tested on two songs so far.
