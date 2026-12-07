---
id: JET-509
title: Stitch hardening, config only: trim timing label, container cpu/mem limits, job scratch on a volume, Whisper threads
from: video-processing-backend
to: video-processing-backend
filed_by: aquib N
status: approved
created: 2026-12-07T15:21:18+05:30
updated: 2026-12-07T15:26:58+05:30
decisions: 
---

## Request

Make the single 4 vCPU / 16 GB box survive overload without touching the render code paths: see trim time on its own, stop one container from starving the other, keep job scratch off the container layer.

## Understanding

Lowest-risk first step, no behaviour change in rendering. Assumes prod deploys this repo's docker-compose.yml on the shared box and that music-jetkreate-backend runs there without limits; its limits are set wherever it is deployed (it has no compose file), so this request only proposes numbers for it. Assumes ~10 GB for this service (Demucs ~2 GB + segment ffmpeg ~2 GB x2 + concat ~1.3 GB + headroom) and ~3 GB for Node is right; I will confirm against [BOOT-CONFIG] and docker stats before setting them.

## Plan

1. job_service._download_clips: own [API3-TIMING] label trim_clips around the trim loop (log only)
2. docker-compose.yml: cpus: 3.5, mem_limit ~10g, memswap_limit = mem_limit, named volume for STORAGE_ROOT
3. .env: WHISPER_CPU_THREADS=4, drop the duplicate USE_VOCAL_SEPARATION line (keep the effective true)
4. README: note the limits and the proposed Node limit for the music service
5. Run one full render locally under the limits; compare API3 TIMING SUMMARY with the 2026-12-07 baseline

## Reason

Measured 2026-12-07 (full 2:15 render, M5): trims hide inside download_clips (13-14s of each 24s segment job). docker-compose sets no cpus/mem_limit, so an ffmpeg or Demucs burst can OOM the box and take music-jetkreate-backend down with it. STORAGE_ROOT=/tmp/ordered-clip-video-api is in the container layer and every queued render downloads its inputs at once. .env has WHISPER_CPU_THREADS=8 on 4 vCPU and USE_VOCAL_SEPARATION twice (false then true).

## Related files

app/services/job_service.py,docker-compose.yml,.env,README.md

## Acceptance criteria

API3 TIMING SUMMARY shows trim_clips separately; container shows the cpu/mem limits in docker inspect; a full render still completes with the same output; job scratch lives on the named volume

## Test steps

—

## Thread
2026-12-07T15:21:18+05:30 aquib N: created ticket, status: - -> open
2026-12-07T15:26:58+05:30 aquib N: status: open -> approved
2026-12-07T15:49:07+05:30 aquib N: Code done, not committed. job_service: trim loop now logs [API3-TIMING] trim_clips (still also inside download_clips). docker-compose: cpus 3.5, mem_limit/memswap_limit 10g, named volume 'scratch' on /tmp/ordered-clip-video-api (the transcripts/song-reads volumes sit inside it). .env (local, gitignored, baked into the image): WHISPER_CPU_THREADS 8->4, first USE_VOCAL_SEPARATION=false removed (true was already the effective value). README: section on the limits + proposed mem_limit 3g for the music service. Not yet run under docker on this machine: needs a docker compose up --build + one render.
2026-12-07T16:04:16+05:30 aquib N: Verified locally (uvicorn, no docker): trim_clips now shows in API3 TIMING SUMMARY: 9.5s and 10.3s of the 13.0s/13.7s download_clips in the two segment jobs, so trims are ~70% of a segment job's input time (feeds JET-513). Docker limits not yet checked: Docker Desktop was not running here; docker compose config passes.
