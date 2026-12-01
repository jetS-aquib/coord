---
id: JET-483
title: Model catalog as published data: 'models' bundle, publish validator, server-only
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-01T12:28:59+05:30
updated: 2026-12-01T13:07:58+05:30
decisions: D-112
---

## Request

—

## Understanding

Study: ~/.claude/plans/pasted-content-id-1330-system-wide-distributed-hollerith.md. Phase 3a. Models, capabilities, limits, price, status and per-step/tier policy become a versioned bundle an admin publishes. Steps and adapters stay code. Depends on the resolver and ConfigPointerV1.

## Plan

1. Zod CatalogV1 in configBundlesV1.ts; bundle excluded from public /config routes.
2. Validator: refs exist, model caps cover step requires, adapter loaded, credentialRef env present, no step loses its last active model.
3. Resolver reads live catalog (10s cache), code seed as fallback.
4. Seed v1 = today's models.

## Reason

—

## Related files

—

## Acceptance criteria

Publishing a catalog that gives treatment a model without json_schema is refused with a clear error; a valid change of treatment default takes effect for new renders within 10s with no deploy.

## Test steps

—

## Thread
2026-12-01T12:28:59+05:30 aquib N: created ticket, status: - -> open
2026-12-01T12:29:20+05:30 aquib N: linked decision D-112 (Models are published data checked against steps and adapters in code; no gateway service)
2026-12-01T13:07:58+05:30 aquib N: status: open -> approved
