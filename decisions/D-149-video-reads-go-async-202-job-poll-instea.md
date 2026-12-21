---
id: D-149
title: Video reads go async (202 + job poll) instead of raising the load balancer timeout
date: 2026-12-21
status: active
superseded_by: 
repos: music-jetkreate-backend, video-processing-backend
tickets: JET-588
---

## Context

The GCP load balancer in front of mcn-video-processing.jetkreate.com cuts requests at 30 s. POST /api/v1/video-analysis is synchronous and took over 30 s on a 2:41 YouTube video on staging (2026-12-21), so director references fail with 504 'stream timeout'. video-fetch (17 s here) will hit the same limit on longer videos.

## Options considered

1. Raise the backend service timeout to 300 s: no code, but the load balancer is not in our control right now. 2. Make both endpoints answer 202 with a job and poll GET /api/v1/jobs/{id}, like renders already do.

## Decision

Option 2, opt-in per request so the synchronous path stays for any other caller (additive).

## Reason

It is the only fix we can ship without infra access, and it matches how renders already survive the same 30 s limit (D-074).

## Consequences

Two-step calls (start, poll) in the music backend; video-processing job store holds analysis/fetch results too. If the timeout is raised later, the sync path still works and nothing needs undoing.
