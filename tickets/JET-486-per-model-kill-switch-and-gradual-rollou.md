---
id: JET-486
title: Per-model kill switch and gradual rollout for preview models via PostHog
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-01T12:29:03+05:30
updated: 2026-12-01T14:43:15+05:30
decisions: D-114
---

## Request

—

## Understanding

Study: ~/.claude/plans/pasted-content-id-1330-system-wide-distributed-hollerith.md. Phase 4. PostHog switches model-<id>: fail open for active, closed for preview (posthog-node returns undefined on cold start and wipes all flags on a 402). Rollout result stored in the snapshot.

## Plan

1. Resolver gate reads model-<id> with status-aware default.
2. Preview models only for users in the flag's rollout.
3. Tests for undefined/402 behaviour.

## Reason

—

## Related files

—

## Acceptance criteria

Turning model-X off moves new calls to the fallback within 30s; with PostHog unreachable, active models still run and preview models do not.

## Test steps

—

## Thread
2026-12-01T12:29:03+05:30 aquib N: created ticket, status: - -> open
2026-12-01T12:29:20+05:30 aquib N: linked decision D-114 (The live config version is held in Mongo; PostHog only mirrors it and switches/rolls out models)
2026-12-01T14:43:15+05:30 aquib N: status: open -> approved
