---
id: D-174
title: Cuts and shot lists do not follow a listen to the voice; story clips keep eyes off the camera
date: 2026-12-30
status: active
superseded_by: 
repos: music-jetkreate-backend
tickets: JET-569
---

## Context

JET-569 asked for a listen to each song that drives acting and cuts.

## Options considered

Ship the voice map; use it for cuts only; use it for acting only; drop it and fix what makes people look posed

## Decision

No voice map. Cuts stay as they are. On Omni, story clips with people in them are told to keep their eyes off the camera.

## Reason

Cuts: 13 of 206 in three saved films fall in a held note (pitch tracked in the voice). Word lengths do not show held notes, and Gemini named about two thirds of them wrong. Acting: a blind AI judge that heard the voice preferred today's shot list 11 of 12 with acting notes, and 6 to 6 with only force and feeling. Eyes: 11 of 16 clips looked into the camera for half the time or more, 2 of 16 with the line; jumps 3 and 2. A matching rule in the scene planner changed nothing (3 of 15 stills both ways).

## Consequences

No extra AI call per song. Batch 8 has no feeling per line yet; the listen gave steady feelings, so it can be built there. Better held notes would need pitch tracking in the video service. Eyes measured on Omni only, not on Seedance.
