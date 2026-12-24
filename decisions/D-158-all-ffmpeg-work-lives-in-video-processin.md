---
id: D-158
title: All ffmpeg work lives in video-processing-backend; the music backend runs none
date: 2026-12-25
status: active
superseded_by: 
repos: music-jetkreate-backend, video-processing-backend
tickets: JET-604, JET-605
---

## Context

The music backend still runs ffmpeg for QA frames, brightness, panel crop, voice slices and older shared routes.

## Options considered

—

## Decision

video-processing gains the missing steps, then the music backend drops ffmpeg from its code and image.

## Reason

One place for media work (dev).

## Consequences

video-processing deploys before the music backend.
