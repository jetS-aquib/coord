---
id: JET-489
title: Clip adapter interface with start/status and the Omni adapter; re-attach to in-flight clips on resume
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-01T12:29:07+05:30
updated: 2026-12-01T15:32:13+05:30
decisions: 
---

## Request

—

## Understanding

Study: ~/.claude/plans/pasted-content-id-1330-system-wide-distributed-hollerith.md. Phase 6a. generateClipV1 becomes the google-interactions adapter behind start/status; the operation id is stored on the clip so a restart re-attaches instead of paying again. Still Omni only.

## Plan

1. ClipAdapter {start, status}; dispatch by snapshot adapter.
2. Persist operationId on the clip; reclaimInFlightClipsV1 polls it first.
3. Gate interactions.get in callGate.

## Reason

—

## Related files

—

## Acceptance criteria

Kill the server mid-clip, restart: the clip completes from the same provider operation with no second charge.

## Test steps

—

## Thread
2026-12-01T12:29:07+05:30 aquib N: created ticket, status: - -> open
2026-12-01T15:32:13+05:30 aquib N: status: open -> approved
