---
id: JET-482
title: Live config version is held in Mongo, not inferred from PostHog: ConfigPointerV1 for every bundle
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: done
created: 2026-12-01T12:28:57+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: D-114
closed: 2026-12-07
---

## Request

—

## Understanding

Study: ~/.claude/plans/pasted-content-id-1330-system-wide-distributed-hollerith.md. Today if PostHog is down the manifest serves the NEWEST bundle, so a saved-but-untested version can go live. Independent of the model work but required by the models bundle.

## Plan

1. ConfigPointerV1 {bundle, version, activatedBy, activatedAt}.
2. activate writes Mongo first, then mirrors to PostHog ui-config.
3. manifestV1 reads Mongo pointer; PostHog only as a hint; 10s cache.

## Reason

—

## Related files

—

## Acceptance criteria

Save a new starters version without activating, stop PostHog (flags.posthog.remote=false): manifest still serves the active version, not the newest.

## Test steps

1. `npx vitest run src/modules/config`: all pass, including the two JET-482 checks.
2. On staging, admin console > Config > starters: make version N live. The response has `mirrored: true`, and `GET /api/v1/config/manifest` shows `source: "mongo"` with starters N.
3. Save starters N+1 and do not make it live.
4. Turn PostHog off for the server (`flags.posthog.remote=false`, or unset POSTHOG_API_KEY) and restart. The manifest still serves starters N, not N+1.
5. Make N+1 live with PostHog still off. The response is `mirrored: false`, and the manifest serves N+1 within 10s.

## Thread
2026-12-01T12:28:57+05:30 aquib N: created ticket, status: - -> open
2026-12-01T12:29:20+05:30 aquib N: linked decision D-114 (The live config version is held in Mongo; PostHog only mirrors it and switches/rolls out models)
2026-12-01T12:32:09+05:30 aquib N: status: open -> approved
2026-12-01T12:37:02+05:30 aquib N: Built. New ConfigPointerV1 (one row per bundle). Activate writes Mongo first, then mirrors ui-config; PostHog failure returns mirrored:false instead of 500. manifestV1 reads pointers (10s cache), falls back per bundle to ui-config/env/newest as before, and copies a ui-config or env pointer into Mongo the first time it sees one (never the newest-version guess). Contract api-admin.md updated. Tests: 2 new in configBundles.test.ts.
2026-12-01T12:37:40+05:30 aquib N: status: approved -> in_progress
2026-12-01T12:37:40+05:30 aquib N: status: in_progress -> review — built; see the BUILT note and Test steps
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
