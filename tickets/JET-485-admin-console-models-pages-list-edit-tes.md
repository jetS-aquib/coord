---
id: JET-485
title: Admin console: Models pages (list, edit, test, make live, usage)
from: music-jetkreate-backend
to: music-jetkreate-web
filed_by: aquib N
status: done
created: 2026-12-01T12:29:02+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: 
closed: 2026-12-07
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
2026-12-01T13:22:27+05:30 aquib N: Built (uncommitted): System > Models (/system/models: versions, selected version validated against this build + diff vs live, Make live/Roll back with type-to-confirm and re-auth retry, smoke Test with per-step results, schema-driven editor saving POST /models) and Usage tab (/system/models/usage: by model/step/version, date range, CSV). Nav item gated on models.read. Avg time only: the usage API has no p95. Test steps: 1) Sign in as owner, open System > Models: v1 (seed) is listed, live says 'none'. 2) On v1 click Test, tick one text step: rows show OK + latency. 3) In the editor add a model (e.g. gemini-3.6-flash) and set it as a step's default, Save version: v2 appears; a bad credentialRef shows the 422 errors inline. 4) Open v2, Make live (type v2, sign in again if asked): v2 shows live; then open v1 and Roll back: v1 live. 5) Usage tab: switch Group by model/step/version, rows show calls, failures, cost.
2026-12-07T15:22:58+05:30 aquib N: status: approved -> done — bulk close requested by aquib N
