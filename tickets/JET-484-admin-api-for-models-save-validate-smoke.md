---
id: JET-484
title: Admin API for models: save, validate, smoke-test, activate, usage
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: done
created: 2026-12-01T12:29:00+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: D-112
closed: 2026-12-07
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

1. `npx vitest run src/routes`: all pass. The access test covers the new routes, their re-auth and audit names.
2. As an ops admin in the console (or with curl): `GET /api/admin/models`, `POST /api/admin/models`, `POST …/:v/test` and then `POST …/:v/activate` all work, and each write leaves an AuditLog row (`models.save`, `models.test`, `models.activate`).
3. As a viewer: the GETs work, and `POST /api/admin/models` returns 403.
4. Make a version live with a sign-in older than 10 minutes: the server asks you to sign in again.
5. `GET /api/admin/models/usage?groupBy=step` shows calls, errors, cost and average ms per step. `GET /api/admin/renders/:jobId` includes `render.models`.

## Thread
2026-12-01T12:29:00+05:30 aquib N: created ticket, status: - -> open
2026-12-01T12:29:20+05:30 aquib N: linked decision D-112 (Models are published data checked against steps and adapters in code; no gateway service)
2026-12-01T13:08:02+05:30 aquib N: status: open -> approved
2026-12-01T13:15:53+05:30 aquib N: Built. src/modules/models/modelsAdmin.routes.ts at /api/admin/models: GET list (+ steps), GET usage, GET :version (+ validation), POST save (422 catalog_invalid with errors), POST :version/test (text/vision only, ≤30 calls, under a jobId so nobody is charged), POST :version/activate (C2 re-auth, re-validated, rollback = older version). New permissions: models.read (all roles), models.write and models.activate (owner, ops). The admin render detail returns render.models and step/modelId on calls. Contract api-admin.md has a Model catalog section for JET-485.
2026-12-01T13:15:53+05:30 aquib N: status: approved -> in_progress
2026-12-01T13:15:53+05:30 aquib N: status: in_progress -> review — built; see the BUILT note and Test steps
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
