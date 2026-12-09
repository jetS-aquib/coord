---
id: D-129
title: Onboarded iris to coordination
date: 2026-12-09
status: active
superseded_by: 
repos: iris
tickets: 
---

## Context

Re-onboarding; iris was offboarded 2026-11-12 (reason not recorded). Stack: pnpm + Turborepo monorepo (Next.js + eve apps, hangar bridge, do-ui, bundled Python video-processing and lipsync). Owns /api/hangar and /api/partner. Depends on video-processing-backend (music-video assembly calls /api/v1/clip-stitching-with-* and /api/v1/jobs via VIDEO_PROCESSING_API_URL) and music-jetkreate-backend (music-studio proxy via MUSIC_BACKEND_URL, jetsynth exchange). Dropped creater-ai-backend/frontend: scan hits were own page routes, Gemini paths and code comments.

## Options considered

—

## Decision

iris joins the platform registry; it owns /api/hangar and /api/partner. Its internal UI routes (/api/ideas, /api/studio, ...) are not registered: no other repo calls them. The vendored apps/iris/services/video-processing does not own /api/v1/*; video-processing-backend does.

## Reason

Active work on iris (music-video) needs cross-repo coordination with video-processing-backend and music-jetkreate-backend.

## Consequences

Cross-repo changes to iris now go through tickets. Known drift risk: vendored video-processing copy vs video-processing-backend. creater-ai-backend still lists iris in depends_on without evidence; its owner should review.
