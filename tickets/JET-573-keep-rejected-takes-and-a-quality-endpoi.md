---
id: JET-573
title: Keep rejected takes and a quality endpoint (split from JET-533)
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-18T13:15:10+05:30
updated: 2026-12-18T13:18:50+05:30
decisions: 
---

## Request

QA throws away the takes it rejects; keep them so we can show what was caught and reshot.

## Understanding

Split from JET-533 so the QA lab can ship alone. clip.rejectedTakes[] and the same on stills {url, stillUrl, reason, kind, severity, at}, kept in the project's GCS folder and deleted with it. GET /render/:jobId/quality returns catches with before/after URLs and a plain sentence per reason, no scores, behind availability flag qaShowcase. Additive.

## Plan

1. Keep rejected takes on clips and stills (additive fields).
2. Delete them with the project.
3. GET render/:jobId/quality with plain reasons; flag qaShowcase.
4. Tests + contract.

## Reason

—

## Related files

—

## Acceptance criteria

A render with a reshot clip returns it from /quality with a before and after URL; old clients see no change.

## Test steps

—

## Thread
2026-12-18T13:15:10+05:30 aquib N: created ticket, status: - -> open
2026-12-18T13:18:50+05:30 aquib N: status: open -> approved
