---
id: JET-486
title: Per-model kill switch and gradual rollout for preview models via PostHog
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: done
created: 2026-12-01T12:29:03+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: D-114
closed: 2026-12-07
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

1. `npx vitest run src/services/models`: all pass.
2. In PostHog, create the flag `model-gemini-3-5-flash` (the key uses dashes in place of dots) and switch it off. Within about 30s, a new `render.treatment` call logs a different model in GenerationLog `modelId`. A render already running keeps its pinned model. Switch the flag back on and new calls return to `gemini-3.5-flash`.
3. Run the server with no `POSTHOG_API_KEY`. Renders and assistant calls use exactly the models they used before, and no preview model is ever chosen.
4. Save a catalog with a `preview` text model in `assistant.text` allowed. Saving gives a warning, not an error. Only users inside its `model-<id>` rollout can pick it in Advanced (`GET /api/v1/models` shows `reason: 'rollout'` for everyone else).

## Thread
2026-12-01T12:29:03+05:30 aquib N: created ticket, status: - -> open
2026-12-01T12:29:20+05:30 aquib N: linked decision D-114 (The live config version is held in Mongo; PostHog only mirrors it and switches/rolls out models)
2026-12-01T14:43:15+05:30 aquib N: status: open -> approved
2026-12-01T14:50:22+05:30 aquib N: Built in music-jetkreate-backend, not committed yet (on top of the uncommitted batch 4). Test steps filled.
2026-12-01T14:50:22+05:30 aquib N: Switch keys: model-<id> with every char outside [A-Za-z0-9_-] as '-'. Read every ensureCatalogFreshV1 (not cached), per person at render start and pinned in modelSnapshot. Default off moves to the next allowed model (reason 'fallback'); a running render keeps its pin by design (D-113).
2026-12-01T14:50:27+05:30 aquib N: status: approved -> in_progress
2026-12-01T14:50:27+05:30 aquib N: status: in_progress -> review — Built, not committed; Test steps filled
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
