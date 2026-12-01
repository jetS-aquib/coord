---
id: JET-479
title: AI usage rows say which step, model and catalog version: GenerationLog + PostHog props, failures and latency
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-01T12:28:53+05:30
updated: 2026-12-01T12:39:48+05:30
decisions: 
---

## Request

—

## Understanding

Study: ~/.claude/plans/pasted-content-id-1330-system-wide-distributed-hollerith.md. Phase 1b. Per-model and per-step cost/latency/error is needed before anyone can compare models. Depends on the resolver request.

## Plan

1. GenerationLog gains step, modelId, catalogVersion, durationMs, fallbackFrom; failed calls also write a row.
2. $ai_generation gets real $ai_provider, step, catalog_version, render_id.
3. Drop dbLogger.MODEL_PROVIDER_MAP in favour of the resolved model's adapter.

## Reason

—

## Related files

—

## Acceptance criteria

A render produces one GenerationLog row per AI call with step+modelId+durationMs; a forced provider error appears as a failed row; PostHog events carry step and catalog_version.

## Test steps

—

## Thread
2026-12-01T12:28:53+05:30 aquib N: created ticket, status: - -> open
2026-12-01T12:39:48+05:30 aquib N: status: open -> approved
