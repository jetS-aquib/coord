---
id: JET-562
title: Music studio: Lip sync toggle and a 'Who sings' panel on the call sheet (Seedance)
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: approved
created: 2026-12-17T19:13:30+05:30
updated: 2026-12-17T19:15:35+05:30
decisions: 
---

## Request

Let a person ask for lip sync on a Seedance music video and check/fix who sings each voice before filming (JET-560).

## Understanding

Backend is built (JET-560): create-and-render takes lipSync: true (400 unless the clip model is Seedance 2.5, the song has heard words and a vocal stem, and asset keys are set). A lip-sync plan's GET carries lipSync: true and singers: [{voice, gender, description, castTag|null, lines:[{start,end,text}]}]; clips carry lipSync and singer. PATCH /api/v1/music-videos/render/:jobId/singers {singers:[{voice, castTag|null}]} changes who sings while in review and returns the plan. Assumptions: the toggle only shows when Seedance 2.5 is the picked video model, and turning it on forces review so the person sees the panel before paying; castTag null shows as 'Off screen'.

## Plan

1. music-studio.tsx: a Lip sync switch next to the video model picker, visible only for seedance-2-5; sends lipSync: true and review: true.
2. call-sheet.tsx: when plan.lipSync, a Who sings panel: one row per voice (gender, description, its lines), a cast picker plus Off screen; save calls the PATCH and refreshes the plan.
3. Mark lip-synced rows on the shot list (a small mic badge with the singer).
4. lib/music-studio/protocol.ts: allow PATCH render/:jobId/singers through the proxy.
5. Show the backend 400 text as-is when lip sync cannot run.

## Reason

Lip sync is opt-in and the singer map is auto-detected; the person must be able to see and fix it before filming (JET-560, D-138).

## Related files

components/music-studio/music-studio.tsx, components/music-studio/call-sheet.tsx, lib/music-studio/protocol.ts

## Acceptance criteria

Seedance picked: the switch shows; on, a render stops at review with Who sings filled in; changing a voice's singer updates the lip-synced rows; Omni picked: no switch.

## Test steps

—

## Thread
2026-12-17T19:13:30+05:30 aquib N: created ticket, status: - -> open
2026-12-17T19:15:35+05:30 aquib N: status: open -> approved
2026-12-17T19:19:12+05:30 aquib N: Built in iris, uncommitted, not tried end to end (needs JET-560 + JET-561 running). Lip sync switch under VIDEO MODEL when the picked (or automatic) model is seedance-2-5; on, create-and-render sends lipSync: true and review: true, and Film now is hidden. Call sheet: WHO SINGS panel from render GET singers (voice, gender, description, first 2 lines in English), picker of cast + Off screen, PATCH render/:jobId/singers then reload. Lip-synced shots carry a mic + singer name. Proxy allows PATCH singers. Backend 400 text shows as-is (existing error path). tsc, oxlint clean; tests 57/57.
2026-12-30T16:42:21+05:30 aquib N: Out of date: JET-606 replaced this switch, and JET-668 finishes it. Suggest closing.
