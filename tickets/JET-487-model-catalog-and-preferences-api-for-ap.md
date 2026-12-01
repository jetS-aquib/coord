---
id: JET-487
title: Model catalog and preferences API for apps; render accepts a model choice per slot
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-01T12:29:04+05:30
updated: 2026-12-01T14:43:17+05:30
decisions: D-115
---

## Request

—

## Understanding

Study: ~/.claude/plans/pasted-content-id-1330-system-wide-distributed-hollerith.md. Phase 5a. GET /api/v1/models (per-user projection: assistantText, stillLook, clip), GET/PUT /api/v1/me/model-preferences, optional models on render/create-and-render/estimate, 409 when a choice is unavailable. Clients send catalog ids only.

## Plan

1. Routes + Zod; ETag on catalogVersion+entitlement.
2. Preferences stored on UserSettings.models; legacy fields mapped.
3. Resolver honours a slot only if allowed + entitled + Advanced flag.
4. New contract .coord/contracts/api-models.md.

## Reason

—

## Related files

—

## Acceptance criteria

Old app without models field renders exactly as before; a disallowed id gets 409 with catalogVersion; estimate changes when a pricier clip model is chosen.

## Test steps

—

## Thread
2026-12-01T12:29:04+05:30 aquib N: created ticket, status: - -> open
2026-12-01T12:29:20+05:30 aquib N: linked decision D-115 (Users pick models only in an opt-in Advanced section with three slots; tiers remain the default)
2026-12-01T14:43:17+05:30 aquib N: status: open -> approved
