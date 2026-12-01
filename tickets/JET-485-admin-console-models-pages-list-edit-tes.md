---
id: JET-485
title: Admin console: Models pages (list, edit, test, make live, usage)
from: music-jetkreate-backend
to: music-jetkreate-web
filed_by: aquib N
status: approved
created: 2026-12-01T12:29:02+05:30
updated: 2026-12-01T13:08:07+05:30
decisions: 
---

## Request

—

## Understanding

Study: ~/.claude/plans/pasted-content-id-1330-system-wide-distributed-hollerith.md. Phase 3c, admin side of the backend models API. Reuse the /system/config page pattern. Depends on the admin models API.

## Plan

1. /system/models list with live version and history.
2. Edit form driven by the catalog schema; validation errors inline.
3. Test button showing per-step results; Make live with re-auth; roll back = activate an older version.
4. Usage tab: calls, errors, p95, cost by model and step.

## Reason

—

## Related files

—

## Acceptance criteria

An admin adds a model, tests it, makes it the treatment default and rolls back, all from the console, without a deploy.

## Test steps

—

## Thread
2026-12-01T12:29:02+05:30 aquib N: created ticket, status: - -> open
2026-12-01T13:08:07+05:30 aquib N: status: open -> approved
