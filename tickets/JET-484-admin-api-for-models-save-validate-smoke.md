---
id: JET-484
title: Admin API for models: save, validate, smoke-test, activate, usage
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-01T12:29:00+05:30
updated: 2026-12-01T13:08:02+05:30
decisions: D-112
---

## Request

—

## Understanding

Study: ~/.claude/plans/pasted-content-id-1330-system-wide-distributed-hollerith.md. Phase 3b. /api/admin/models/* with new RULES_V1 permissions; activate needs re-auth; everything audited. Depends on the models bundle.

## Plan

1. GET list/version, POST save, POST :v/test (fixture call per step, metered to a system account), POST :v/activate.
2. GET usage grouped by model|step|version from GenerationLog.
3. Admin render detail returns plan.modelSnapshot.
4. Update .coord/contracts/api-admin.md.

## Reason

—

## Related files

—

## Acceptance criteria

An ops admin can save, test and activate a catalog; a viewer gets 403; activate without recent sign-in asks for re-auth; each action has an AuditLog row.

## Test steps

—

## Thread
2026-12-01T12:29:00+05:30 aquib N: created ticket, status: - -> open
2026-12-01T12:29:20+05:30 aquib N: linked decision D-112 (Models are published data checked against steps and adapters in code; no gateway service)
2026-12-01T13:08:02+05:30 aquib N: status: open -> approved
