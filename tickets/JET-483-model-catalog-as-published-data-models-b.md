---
id: JET-483
title: Model catalog as published data: 'models' bundle, publish validator, server-only
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: done
created: 2026-12-01T12:28:59+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: D-112
closed: 2026-12-07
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

1. `npx vitest run src/services/models src/modules/config`: all pass.
2. On staging, run `scripts/seed-config.ts`. It saves `models@1`, which is today's models, and does not make it live. `GET /api/admin/models` shows `live: null`.
3. Save a catalog whose `render.treatment` default is a model without `output.json_schema`. You get a 422 that names the step and the missing capability.
4. Save and make live a catalog with `render.treatment` default `gemini-3-pro-preview`. A render started more than 10s later has that model in its `modelSnapshot`. A render started before keeps `gemini-3.5-flash`.
5. `GET /api/v1/config/models/1` returns 404, and the app manifest does not list `models`.

## Thread
2026-12-01T12:28:59+05:30 aquib N: created ticket, status: - -> open
2026-12-01T12:29:20+05:30 aquib N: linked decision D-112 (Models are published data checked against steps and adapters in code; no gateway service)
2026-12-01T13:07:58+05:30 aquib N: status: open -> approved
2026-12-01T13:15:53+05:30 aquib N: Built. 'models' is a config bundle (zod schema in configBundlesV1.ts), server-only: public /config routes, the manifest, the generic admin /config routes and the PostHog backfill all skip it. src/services/models/catalogV1.ts adds validateCatalogV1 (every step has a fitting active default; allowed and tier models fit; adapter callable for the kind in this build; credentialRef env present; replacedBy exists), publishCatalogV1, and the live cache (10s, read at render start and on every text/vision call; no DB or a bad version keeps the current catalog or the seed). The resolver checks status, fit and adapter. Seed v1 = today's models, added to seedV1.ts; Seedance is no longer allowed for render.clip (this build cannot call it), and naming it on a render is still refused as before.
2026-12-01T13:15:53+05:30 aquib N: status: approved -> in_progress
2026-12-01T13:15:53+05:30 aquib N: status: in_progress -> review — built; see the BUILT note and Test steps
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
