---
id: JET-556
title: Video model picker (Omni / Seedance) on the music-video Ready screen
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: approved
created: 2026-12-16T18:08:45+05:30
updated: 2026-12-16T18:55:54+05:30
decisions: 
---

## Request

Let GMJ users pick Seedance as the video model for a music-video render.

## Understanding

Backend already renders Seedance 2.5 and exposes GET /api/v1/models?tier= (clip slot options with price hint) and models.clip on estimate and create-and-render (api-models.md:84-98). Iris sends only tier today (music-studio.tsx:727-733) and its proxy allowlist blocks /api/v1/models (lib/music-studio/protocol.ts:66). Seedance costs ~3.3x Omni and films ~6x slower; it has no end frame, so the 'shots that don't join up' copy is wrong for it. Assumption: shown to all GMJ users via the model-seedance-2-5 rollout.

## Plan

1. Allow /api/v1/models and /api/v1/me/model-preferences in the proxy.
2. Video model row under Quality on the Ready screen, filled from GET models?tier=, with price and slower-filming note.
3. Send models.clip with estimate and create-and-render; refresh estimate on change.
4. Hide the join-up QA line for Seedance; check the Best kill switch like mobile.

## Reason

—

## Related files

components/music-studio/music-studio.tsx, components/music-studio/catalog.ts, lib/music-studio/protocol.ts

## Acceptance criteria

Picking Seedance changes the estimate and the render's plan shows modelKey seedance-2-5.

## Test steps

—

## Thread
2026-12-16T18:08:45+05:30 aquib N: created ticket, status: - -> open
2026-12-16T18:55:54+05:30 aquib N: status: open -> approved
