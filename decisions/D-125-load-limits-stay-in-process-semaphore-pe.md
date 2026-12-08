---
id: D-125
title: Load limits stay in-process (semaphore + pending-job counter + caller retry), no Pub/Sub, until the video service scales horizontally
date: 2026-12-08
status: active
superseded_by: 
repos: video-processing-backend, music-jetkreate-backend
tickets: JET-511, JET-512
---

## Context

The video service runs as one process on one 4 vCPU box and crashes or freezes under load. JET-511 adds a limit on heavy work and a cap on unfinished jobs; JET-512 makes the music backend resend after a 503/429. Pub/Sub or Cloud Tasks would be the usual durable queue, but they are slow to get provisioned.

## Options considered

1) In-process: a BoundedSemaphore around heavy work, an in-memory pending-job count, 503 + Retry-After, and caller retries. 2) Pub/Sub or Cloud Tasks queue in front of the video service.

## Decision

Option 1. No new infrastructure. Everything that limits load lives in the video service's memory.

## Reason

One process means one counter sees all the work. 503 + Retry-After with a caller-side retry gives back-pressure over plain HTTP. Nothing to provision.

## Consequences

REVISIT THE MOMENT THE VIDEO SERVICE RUNS MORE THAN ONE INSTANCE (or the music backend runs more than one). These are per-process and silently wrong across instances: (a) video-processing-backend heavy_gate semaphore (JET-511): the limit becomes N x slots; (b) the MAX_PENDING_JOBS counter (JET-511): each instance counts only its own jobs; (c) the video service's in-memory job queues: lost on restart, which is already true today; (d) caption-preview preview_slot in app/api/v1/routes/lyrics_stitching.py; (e) music-jetkreate-backend jobWaiters map in video-api.service.ts postWithCallback: a callback can land on the other instance, and only the 60s re-POST covers that. At that point move to a shared queue (Cloud Tasks or Pub/Sub) or a Redis/Mongo-backed counter, and replace this decision with coord supersede. Code that depends on this cites the decision ID.
