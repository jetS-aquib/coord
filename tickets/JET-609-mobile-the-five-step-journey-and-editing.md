---
id: JET-609
title: Mobile: the five-step journey and editing a finished video by timestamp, after Iris
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: open
created: 2026-12-25T02:52:25+05:30
updated: 2026-12-25T02:52:25+05:30
decisions: 
---

## Request

Bring the new journey and finished-video editing to mobile once Iris has shipped them (JET-607).

## Understanding

Placeholder so mobile can plan; not ready to build. The API contract does not exist yet, and the design follows what we learn on Iris. The current build keeps its own journey and must keep working for as long as people have it.

## Plan

1. After JET-607 ships, revise this request against the final contract, then approve.
2. Director pitches three ideas; Look; Film; Edit.
3. Editing: pause, say or type the change, see the price, apply, undo.
4. Keep old projects opening in the new journey.

## Reason

Same product on both apps, without rebuilding it twice.

## Related files

src/app/(create), src/lib/generation.ts

## Acceptance criteria

To be written with the contract.

## Test steps

—

## Thread
2026-12-25T02:52:25+05:30 aquib N: created ticket, status: - -> open
