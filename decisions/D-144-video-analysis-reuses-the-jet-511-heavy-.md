---
id: D-144
title: Video analysis reuses the JET-511 heavy-slot gate (threads), not a new asyncio subprocess limiter
date: 2026-12-18
status: active
superseded_by: 
repos: video-processing-backend
tickets: JET-577
---

## Context

JET-577 asked for one process-wide limiter that every ffmpeg call goes through, using asyncio.create_subprocess_exec, sized to the CPU count, with a smaller sub-cap for analysis and a 503 when saturated. JET-511 (D-125) had already built one: media_timeout.run takes a BoundedSemaphore slot (HEAVY_SLOTS, default 2) for every ffmpeg run and Demucs, runs it at nice 10, and kills it at MEDIA_TIMEOUT_SECONDS. 26 call sites already go through it.

## Options considered

A) New asyncio limiter and async subprocesses, rewriting the 26 call sites, most of which run in worker threads, not on the event loop. B) Keep the JET-511 gate, call the analysis passes through asyncio.to_thread, and add an ANALYSIS_SLOTS sub-cap plus an ANALYSIS_MAX_PENDING 503.

## Decision

B. Analysis passes take an analysis slot (default HEAVY_SLOTS-1), then a heavy slot. Over ANALYSIS_MAX_PENDING (default 2) analyses is 503 + Retry-After. The one ffmpeg encode that skipped the gate (caption preview background) now goes through it. ffprobe and 'ffmpeg -filters' stay outside it, as in JET-511.

## Reason

One gate already covers stitching, so analysis and stitching share it without a second mechanism. Slots stay at HEAVY_SLOTS rather than the CPU count because D-125 sized them for memory (2 GB per encode on an 8 GB box), not for cores. The event loop never blocks; a waiting thread holds a threadpool thread, bounded by the pending cap at 3 per analysis.

## Consequences

Per process: one uvicorn worker today. If workers or replicas are added, the gate must move to something shared, as D-125 already says. Moving the stitch pipeline to async subprocesses stays undone until it is needed.
